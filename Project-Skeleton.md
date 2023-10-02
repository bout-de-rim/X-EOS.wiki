## **Project Skeleton for X-EOS**

Welcome to the detailed breakdown of the X-EOS project's structure. This wiki page will guide you through each component and its role in the overarching architecture.

### **1. Overview**

X-EOS is a driver designed to integrate the X-Touch controller from Behringer with the EOS light console, providing users with a seamless and efficient control experience. The system is built modularly, ensuring clean, maintainable code and future scalability.

### **2. Directory Structure**

```
X-EOS/
|-- config/                        # Contains configuration files
|-- communication/                 # Manages communication protocols
|-- mapping/                       # Houses mapping engines
|-- state/                         # Central state management 
|-- observer/                      # Implements the Observer Pattern
|-- utils/                         # General utilities
|-- main.py                        # Main script for execution
|-- README.md                      # Project documentation
```

### **3. Modules and Files Explanation**

#### **3.1. config/**

- **settings.json**: Holds configuration settings like host, port, and device information. This makes it easier to adjust parameters without delving into the core code.

#### **3.2. communication/**

- **osc_comm.py**: Manages OSC (Open Sound Control) communication with the EOS system, leveraging the `python-osc` library.
  
- **midi_comm.py**: Manages MIDI communication with the X-Touch controller using the `mido` library.

#### **3.3. mapping/**

- **eos_mapping_engine.py**: Contains logic to process and map EOS-specific commands and feedback to the system's internal state.

- **xtouch_mapping_engine.py**: Maps X-Touch interactions to the internal state, ensuring that user interactions on the controller reflect accurately on the EOS system.

#### **3.4. state/**

- **state_manager.py**: A critical component, the state manager maintains the system's central state. Both EOS and X-Touch mapping engines interact with it, ensuring consistent and synchronized operations.

#### **3.5. observer/**

- **observer.py**: Implements the Observer Pattern. This design pattern ensures that when the state changes, relevant components (observers) get notified and can react accordingly.

#### **3.6. utils/**

- **json_handler.py**: As the configuration is JSON-based, this utility assists in reading and writing JSON files, ensuring structured and error-free configurations.

### **4. Execution**

**main.py**: This is the starting point of the X-EOS system. It initializes required components and manages the overall execution flow.

### **5. Documentation**

To understand the project in its entirety, it's recommended to explore each module/file individually. Each component has been documented comprehensively to provide clarity on its purpose and functionality.

---

This wiki page should serve as a guide to navigate the project and understand its structure. For more information or queries, kindly refer to the main documentation in `README.md` or contact the project maintainers.

--- 

With this wiki page, contributors and team members should have a clear understanding of how the project is structured and where to locate specific functionalities.