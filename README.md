https://os.phil-opp.com/pt-BR/freestanding-rust-binary/
1
rustup target add thumbv7em-none-eabihf
cargo build --target thumbv7em-none-eabihf

2
https://os.phil-opp.com/pt-BR/minimal-rust-kernel/
cargo bootimage
qemu-system-x86_64 -drive format=raw,file=target/x86_64-blog_os/debug/bootimage-blog-os.bin
