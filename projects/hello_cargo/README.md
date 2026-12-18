To try this example, open a terminal on this directory and run:

1. `cargo build` to compile the crate
2. `cargo run` to build (if needed) and run the app

Lessons from this project:

1. `cargo new` creates a new Cargo project.
2. `cargo build` builds the project (by default outputs the executable to `target/debug`).
3. `cargo run` both builds (when needed) and runs the project (platform agnostic!).
4. `cargo check` runs considerably faster than `cargo build` at the expense of not producing an executable. Good for checking that the code still compiles between changes.
5. `cargo build --release` creates an optimized executable at `target/release`. This takes considerably longer than plain old `cargo build` but these releases run faster than the debug builds. Benchmarks should be run against these releases instead of the debug ones. Use `cargo build` during development, where you recompile often and fast builds matter more.
