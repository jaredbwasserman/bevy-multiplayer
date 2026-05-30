# bevy-multiplayer

This is a simple example of how multiplayer can be achieved in [bevy](https://bevyengine.org/) using [renet](https://github.com/lucaspoffo/renet). [Associated blog article](https://dev.to/cuddlybunion341/multiplayer-in-rust-using-renet-and-bevy-17p6)

## Inspiration

* https://github.com/lucaspoffo/renet/tree/master/demo_bevy
* https://github.com/lucaspoffo/renet/blob/master/renet/examples/echo.rs

## Demo

https://github.com/CuddlyBunion341/bevy-multiplayer/assets/53896675/a33706ad-8e44-46af-aa05-b0d046d8509e

## Setup

### Prerequisites

* Make sure that you have cargo installed: \
https://doc.rust-lang.org/cargo/getting-started/installation.html

```bash
git clone git@github.com:CuddlyBunion341/bevy-multiplayer
cd bevy-multiplayer
```

## Usage

```bash
# start the server
cargo run --bin server

# start client (as many as you want)
cargo run --bin client
```

Optimizations:

```bash
# use release target for better performance
cargo run --release --bin server
cargo run --release --bin client
```

## License

This project is licensed under the MIT license. For more information, please refer to the [LICENSE](https://github.com/CuddlyBunion341/bevy-multiplayer/blob/main/LICENSE) file.

## TODO
1. Fix the compile errors from `cargo build --bin client`
2. Handle disconnects (pretty sure this is not handled yet)
3. Why is movement so slow... (even for self)?
4. UDP has non-deterministic ordering, so what if an earlier position arrives after a later one?
