## EventFlow — Modern C++ Event Processing Pipeline

EventFlow is a software-focused C++ project that demonstrates modern C++ design principles through a high-performance, thread-safe event processing pipeline.  
It is inspired by real-world backend, infrastructure, and network-security systems.

---

## ✨ Key Features

- Modern C++ (C++17 / C++20 friendly)
- Clear ownership using `std::unique_ptr`
- Zero-copy interfaces using `std::span` and `std::string_view`
- Thread-safe event queue
- Polymorphic event dispatching
- Rule of Zero and RAII throughout the design
- No raw `new` / `delete`
- No shared ownership (`std::shared_ptr` avoided intentionally)

---

## 🏗 Architecture Overview

The pipeline consists of four main components:

1. **Event**  
   An abstract base class representing a generic event.

2. **Concrete Events**  
   Specific event types (e.g. login events, network alerts, system metrics).

3. **Event Factory**  
   Responsible for parsing raw input data and creating strongly-typed events.

4. **Dispatcher**  
   Dispatches events using polymorphism without knowing concrete event types.

---

## 📦 Core Interfaces

### Event abstraction

```cpp
class Event {
public:
    virtual ~Event() = default;
    virtual std::string_view type() const noexcept = 0;
    virtual void handle() const = 0;
};
