# ParadoxPE

ParadoxPE is an independent, extremely modular, and high-performance physics engine (and mathematics core) for the Tileline ecosystem. 

Designed with zero-allocation constraints and a strict focus on tick-rate stability, it operates completely independently from rendering pipelines. It has **no dependencies** on the Tileline core engine (`tl-core`) or its runtime, allowing it to be easily integrated into any external Rust project. 

The only external dependency is `nalgebra`.

## License
This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

---
Part of the [Berrycomp](https://github.com/berrycomp) ecosystem.
