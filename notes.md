instead of cargo-tarpulin use cargo-llvm-cov

installation:
    rustup component add llvm-tools-preview
    cargo install --locked cargo-llvm-cov

measuring coverage:
    cargo tarpaulin --ignore-tests -> cargo llvm-cov : coverage summary in terminal
    cargo llvm-cov --html : detailed, interactive HTML report

