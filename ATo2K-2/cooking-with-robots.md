# A Tale of Two Kitchens II - Cooking with Agents.


It's been a while since [A tale of two Kitchens](https://dev.to/ldrscke/a-tale-of-two-kitchens-hypermodernizing-your-python-code-base-3jnh).
Programming has changed a lot since then, now most code I produce is written by coding agents.
This post is about tooling for Python, but the principles applies to other languages too.

So the question is do we still need to keep our code clean and legible and do automated linters and other static analysis tools still make sense in this era?
TL;DR: Yes, but the tooling has changed and new tools have emerged.
Deterministic tools are now more valuable than ever to prevent our code becoming an unmaintainable mess of slop.

## Linting

Possibly agents do not care as much as humans when it comes to consistent formatting and style, but at the end of the day, we still have to read and understand the code.

Ruff has become the all-in-one goto linter for most use cases.
It replaced tools like [isort](https://pycqa.github.io/isort/), [black](https://github.com/psf/black), [flake8](https://flake8.pycqa.org/en/latest/) and dozens of [flake8 plugins](https://github.com/DmytroLitvinov/awesome-flake8-extensions), and (to a lesser extend) specialized tools like [pyupgrade](https://github.com/asottile/pyupgrade) or [bandit](https://github.com/PyCQA/bandit).
Those tools or plugins fix gaps in what ruff provides, are often more comprehensive in their area and faster to integrate new checks.

The way we run ruff has changed, formerly we did it manually, or with an IDE plugin.
Today we want to ensure that our agent formats our code as we go along.
Putting this into the agent instructions `always use ruff to format and lint the code` is helpful, but not guaranteed to have the desired outcome.
Instead we force it to execute ruff in a hook.
To illustrate this here is a simplified example of what this would look like:

```json
{
  "hooks": {
    "PostToolBatch": [
      {
        "matcher": "Write|Edit|MultiEdit",
        "hooks": [
          {
            "command": "ruff check --fix-only",
            "description": "Step 1: Auto-fix with Ruff",
            "type": "command"
          },
          {
            "command": "ruff format",
            "description": "Step 2: Auto-format with Ruff",
            "type": "command"
          },
          {
            "command": "ruff check --no-fix",
            "description": "Step 3: Report the remaining Ruff lint errors",
            "type": "command"
          },
        ],
      }
    ]
  },

```

Do not cut and paste this verbatim into your `.claude/settings.json` to make it work you have to restrict the commands to the correct file types and just act on the files that were affected.

```json
    "command": "jq -r '.[].tool_input.file_path' | grep '\\.py$' | sort -u | xargs -r ...",
```

## Type Checking

There is some evidence that in a fully and cleanly typed code base agents produce better results.
It makes it easier for humans and agents to reason about data types and flow, and catches a certain class of errors in the typechecker.

> Type hints alone do not automatically make coding agents faster or more accurate, though pairing them with an active type checker improves reliability.

This is most effective if you follow the *'[make illegal states unrepresentable](https://kobzol.github.io/rust/python/2023/05/20/writing-python-like-its-rust.html)'* design principle, popularized by Rust.
In Python we achieve this with concepts like `enum`, `TypedDict`, `NewType` and specialized classes via `dataclass` or `pydantic`.
Making the objects immutable also helps to insure us against unexpected side effects.

```python
import enum
import dataclasses
from typing import NewType

CarId = NewType("CarId", int)
DriverId = NewType("DriverId", int)


@enum.verify(enum.UNIQUE)
class RideType(enum.StrEnum):
    individual: "INDIVIDUAL"
    shared: "SHARED"
    ...


@dataclasses.dataclass(frozen=True, slots=True)
class RideInfo:
    car_id: CarId
    driver_id: DriverId
    ride_type: RideType
    ...


class Database:
    def get_car_id(self, brand: str) -> CarId: ...
    def get_driver_id(self, name: str) -> DriverId: ...
    def get_ride_info(self, car_id: CarId, driver_id: DriverId) -> RideInfo: ...
```

### Modern Type Checkers

A few years ago [mypy](https://mypy-lang.org/) was the most popular typechecker and the reference implementation.
Today we have three viable alternatives [pyrefly](https://pyrefly.org/), [ty](https://docs.astral.sh/ty/) and [zuban](https://docs.zubanls.com/en/latest/) all written in Rust and orders of magnitude faster.
All three of them also implement a language server with the `LSP` ([Language Server Protocol](https://circleci.com/blog/claude-code-lsp/)).
The Language Server Protocol was invented to work with IDEs to give you immediate feedback in your editor, wiring it into an agent lets it read code by meaning instead of by string match.
The bigger the codebase, the more a wrong guess about a symbol costs, and the more that structural view pays off.
You make you agent aware of the LSP in your configuration:

```json
{
  "enabledPlugins": {
    "ty-lsp@local": true
  }
}
```

You can also force the agent to execute the typechecker after every edit, just like we did with the linter earlier.
Both combined guide and enforce cleaner typing and reduce the risk of introducing errors.

The three take different approaches to type inference, gradual adoption, and spec conformance.

- `ty` prioritizes speed, fine-grained incremental re-checking, and low-noise gradual adoption.
- `Zuban` focuses on high spec conformance and low memory usage.
- `Pyrefly` focuses on fast, large-scale codebases and infers types aggressively ("infer first, refine later").

Due to their different philosophies, they tend to catch different errors in your code logic.
I recommend to try out more than one and see which one works best with your codebase and enforce it in CI, and use the other ones to augment it to achieve the best results.

In my open source projects `fastkml` and `pygeoif` I typecheck with all three of them and they have unearthed some bugs, that one or the other missed.


### Type Annotating Legacy Code

Many legacy code bases are still poorly typed, maybe they originally were written in Python 2, or they simply were started before typechecking became popular.
We all have the best intentions to eventually get round to proper annotate them, but this is a chore, and time consuming.
Coding agents alone can already make this easier, `pyrefly infer` or `ruff check --fix` can annotate some of the parameters and return values, but this is still not perfect and will leave gaps and wrong guesses.

Another approach is to observe the code when it is running and add the observed types as annotations.
The results of the observation can then guide an agent to add the missing types, or flag when an observed type does not conform to the expected one.

There are two main contenders in this area `MonkeyType` and `RightTyper`.
MonkeyType has seen its first public release in 2017 as version 17.12.
It is mature and reliable, but running it will have a negative effect on how fast you code or tests will run.
RightTyper on the other hand is much younger and built for speed, but can be buggy at times.

They both can add type annotations directly to your code or produce type stubs.
Treat the output as a recommendation, not a finished, polished end-product.

> With MonkeyType, it's very easy to add annotations that reflect the concrete types you use at runtime, but those annotations may not always match the full intended capability of the functions.
> Similarly, MonkeyType may generate a concrete List annotation where an abstract Sequence or Iterable would be more appropriate.
> MonkeyType's annotations are an informative first draft, to be checked and corrected by a developer.

I recommend to run the test on CI with one of the tools and use the information they produce for further improvements.

Personally I used type annotations for a long time, because of the documentation they provide and the additional safety net a type checker gives me.
But when `mypy` first reported

```
Argument ... of ... is incompatible with supertype ...; supertype defines the argument type as ...
This violates the Liskov substitution principle
```

I fell in love with typing, which is a nice segway to the next topic.

## Architectural Static Analysis

With the `L` of [SOLID](https://www.digitalocean.com/community/conceptual-articles/s-o-l-i-d-the-first-five-principles-of-object-oriented-design) out of the way we can concentrate on:

- **S** – Single Responsibility Principle: A class or module should have only one reason to change, meaning it focuses on a single responsibility rather than mixing unrelated tasks like authentication, email sending, and logging.
- **O** – Open/Closed Principle: Software entities should be open for extension (adding new behavior) but closed for modification (avoiding edits to existing, working code).
- **I** – Interface Segregation Principle: Clients should not be forced to depend on methods they do not use; split large interfaces into smaller, focused ones.
- **D** – Dependency Inversion Principle: High-level and low-level modules should depend on abstractions rather than concrete implementations.

These are more abstract and hard to encode as rules that can be enforced.
Algorithms that can give us hints and discover when your codebase degrades have been around for a long time.

- McCabe’s Cyclomatic Complexity, Halstead Complexity Measures, and Cognitive Complexity are used to detect complex code
- LCOM4 (Lack of Cohesion of Methods) measures whether a single Python class is doing too many unrelated jobs.
- CBO (Coupling Between Objects) measures how tightly bound a class or module is to the rest of the codebase.
- Leiden clustering is an advanced graph community detection algorithm used in architecture recovery and automated refactoring tools to group tightly coupled functions, classes, or modules into clean packages or microservices.
- Rabin-Karp & Suffix Trees for clone detection.

Historically the output produced was hard to read, interpret and to act on.
In the last years tools have emerged that present their findings in a more human readable way, and also can produce structured JSON output and act as MCPs for agentic use.

They can diagnose:

- 🪦️ **Dead code** - unreachable code you can safely delete.
- 👥 **Duplicate code** - copy-pasted and structurally similar code worth merging.
- 🍝️ **Complexity** - functions and executable class suites that are hard to read and test.
- 🏗️ **Architecture** - circular imports, layer rule violations (clean / layered / hexagonal / MVC presets), and auto-detected module communities that reveal how your code is actually structured.
- 🧩 **Class design** - classes that do too much or depend on too much.

Personally I use [pyscn](https://github.com/ludo-technologies/pyscn) together with the [improve-codebase-architecture](https://www.aihero.dev/skills-improve-codebase-architecture) skill to prevent my code from degrading.

Alternative tools in this category (unsorted) are:

- [repowise](https://github.com/repowise-dev/repowise) Codebase intelligence for AI and humans: code health scores, auto-generated docs, git analytics, dead code detection, and architectural decisions via MCP.
- [Deply](https://github.com/vashkatsi/deply) static code analysis tool for Python that helps you communicate, visualize and enforce architectural decisions in your projects.
- [Fensu](https://github.com/sqlstack-io/fensu) checks repository architecture: import boundaries, module roles, and function shape for Python, Rust, TypeScript, JavaScript, and Svelte.
- [ARCLUX](https://github.com/GSF-001/ARCLUX) Dependency graph, impact analysis, and structural convention checking for your codebase. CLI + web dashboard + MCP for AI.
- [Aesop](https://mojzis.github.io/aesop/) is a collection of tools with a single MCP to orchestrate and integrate them.

You can also integrate use these tools with a code review agent to provide better results, or run them on CI to get a feeling how your codebase evolves over time.

For a more exhaustive list, or when you find another tool that is not mentioned here, there is an open discussion thread [Code Quality Tools Beyond Linting](https://github.com/astral-sh/ruff/discussions/20699) in the ruff repository where more tools like this are listed.
