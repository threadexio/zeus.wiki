# What are runtimes?

Runtimes are a way for `zeus` to work with a variety of container systems. They are very similar to drivers for your webcam or GPU. They abstract the complexity of managing a container system and give `zeus` the ability to work with many systems, provided there is a compatible working runtime.

# But I'm a normal user, why should I care?

You should care because if you don't like or can't have `Docker` installed, runtimes give you the option to use an alternative, like `podman` or `systemd-nspawn`.

# So how do I use a different runtime?

This is very easy, every time you run `zeus` make sure to give it the `--rt` argument with your runtime's name. You can figure out your runtime's name by doing:

```bash
$ zeus runtime -l
```

This will display a list of all available working runtimes.

# A runtime is not available for my favorite container manager

You now have 3 options:
 - Search on the internet
 - Try to make one yourself
 - Ask on the internet for help

# So how do I make one?

The development workflow of a runtime is something like this:

0. Clone `zeus`: `git clone https://github.com/threadexio/zeus`
1. Create a new rust library: `cargo new --lib "zeus_rt_<container software>"`
2. Open the new library's `Cargo.toml` and make the following changes:
    - Under the `[package]` section add:
```toml
[lib]
name = "rt_<container software>"
crate-type = ["cdylib"]

[dependencies.zeus]
path = "../zeus/" # or path to the zeus repo
```
3. Delete the default `lib.rs` contents.
4. At the top of `lib.rs` add:
```rust
use zeus::declare_runtime;
```
5. Bellow the use statements create a new struct. It will hold any global state or data your runtime might need.
6. Implement a `new` constructor or `#[derive(Default)]`.
7. Bellow all that add:
```rust
declare_runtime!(<the struct from before>, <the struct from before>::new);
```
or
```rust
declare_runtime!(<the struct from before>, <the struct from before>::default);
```
8. Implement `zeus::machine::IRuntime` for that struct and you are good to go.

Extra documentation about each method of `IRuntime` can be found as `rustdoc`s.

To test your work:
1. Build the library
2. Copy `librt_<container software>.so` from the target directory to `zeus`'s runtime directory, you can find the runtime directory with `zeus --version | grep -i RUNTIME_DIR | awk '{print $NF}'`
or
2. Point `zeus` to the target directory with: `zeus --rtdir target/debug ...` or `zeus --rtdir target/release ...`
3. You can now test if your runtime works correctly by trying out all the functionality of `zeus`, syncing, removing, upgrading, etc. Just remember to add `--rt "<container software>"` on every `zeus` command.

## My runtime needs extra files to work

This is fine, just make sure to install them inside `zeus`'s data directory (`/usr/share/zeus`) or somewhere else. If you install them inside the data directory, you code will be able to access them with `./some-necessary-file.txt`, if you choose install them somewhere else, you will have to use an absolute path to access them.