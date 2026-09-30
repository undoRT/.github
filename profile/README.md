# undoRT

## An Open-Source Deterministic Real-Time Platform for Industrial Automation

**undoRT** is an open-source ecosystem for next-generation industrial automation, designed to deliver deterministic execution, low-latency performance, and predictable behavior on modern hardware.

Its mission is to provide a complete alternative to proprietary automation stacks by combining a real-time operating system, a high-performance SoftPLC runtime, native code generation, and industrial communication technologies into a unified development pipeline.

## Core Components

The undoRT ecosystem is composed of modular projects that work seamlessly together:

* **[undoStudio](https://github.com/undoRT/undoStudio)** `Desktop IDE`
  Desktop IDE for the undoRT industrial automation ecosystem, optimized for IEC 61131-3 Structured Text.

* **[undoOS](https://github.com/undoRT/undoOS)** `Core OS`
  A Linux distribution optimized with PREEMPT_RT and tailored for industrial workloads, minimizing non-deterministic latency across multiple hardware platforms.

* **[undoPLC](https://github.com/undoRT/undoPLC)** `Runtime`
  A high-performance, multi-threaded SoftPLC runtime designed to exploit deterministic scheduling and modern multi-core architectures.

* **[undoBUS](https://github.com/undoRT/undoBUS)** `Fieldbus`
  Deterministic fieldbus communication with native user-space Masters support:
  * **EtherCAT**: through the use of the IgH EtherLab technology stack.
  * **Others**: to develop.

* **[st2cpp](https://github.com/undoRT/st2cpp)** `Compiler`
  A transpiler that converts IEC 61131-3 Structured Text (ST) programs into optimized native C++ code for maximum execution performance.

* **[undoImport](https://github.com/undoRT/undoImport)** `Migration`
  Migration tools for importing and converting existing TwinCAT and CODESYS projects into the undoRT ecosystem.

## Development Pipeline

~~~text
Legacy PLC Projects
        │
        ▼
   undoImport
        │
        ▼
  st2cpp (ST → C++)
        │
        ▼
 undoPLC Runtime
        │
        ▼
 undoOS + undoBUS
        │
        ▼
 Deterministic Execution
~~~

1. **Import** existing supported commercial projects (like TwinCAT, CODESYS etc...) using **undoImport**.
2. **Compile** IEC 61131-3 Structured Text into optimized native C++ through **st2cpp**.
3. **Execute** the generated application inside **undoPLC**, running on **undoOS** and communicating through **undoBUS** for deterministic industrial control.

## Get Started

Explore the repositories, experiment with the toolchain, and contribute to the development of an open ecosystem for deterministic industrial automation.

Contributions, bug reports, feature requests, and pull requests are always welcome.

## Contact

* Website: [www.undort.com](https://www.undort.com)
* Email: [salvatore.bamundo@undort.com](mailto:salvatore.bamundo@undort.com)

---

*The future of open-source industrial automation.*
