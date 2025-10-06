# Demo: Simplifying Shiboken6 Usage with Shiboken6Tools CMake Package

---

## Slide 1: Shiboken6 Recap & Motivation

- **What is Shiboken6?**
  - In-house, generic tool for generating Python bindings from C++ code.
  - Not limited to Qt – can be used for any C++ library.
- **Why is it important?**
  - Enables seamless integration of C++ libraries into Python projects.
  - Used by PySide, but also valuable for custom bindings.

---

## Slide 2: Previous Approach – Drawbacks

- **Old workflow for using Shiboken6 in CMake:**
  - Required custom scripts like `pyside_config.py` to locate shiboken, Python, and linker flags.
  - Users had to manually handle:
    - Finding the shiboken6 binary and include paths.
    - Setting up Python include/link flags.
    - Managing platform-specific quirks.
  - **Result:**
    - Complex, error-prone `CMakeLists.txt` files.
    - Extra files/scripts needed in every project.
    - Harder for new users and automation tools.
    - **Difficult to integrate with modern Python build systems like [scikit-build-core](https://github.com/scikit-build/scikit-build-core)**, which expect CMake packages to be discoverable in the Python environment.

---

## Slide 3: New Approach – Shiboken6Tools CMake Package

- **What’s new?**
  - `Shiboken6Tools` now ships a CMake function:
    **`shiboken_generator_create_binding()`**
  - Users simply:
    - `find_package(Shiboken6Tools REQUIRED)`
    - Call the function with their binding parameters.
- **Benefits:**
  - No need for `pyside_config.py` or custom path logic.
  - Minimal, clean `CMakeLists.txt` for end users.
  - **Works out-of-the-box with [scikit-build-core](https://github.com/scikit-build/scikit-build-core):**
    - scikit-build-core automatically finds the Shiboken6Tools CMake package from the active Python environment’s site-packages.
    - Simplifies packaging and distribution of Python/C++ hybrid projects.
- **Demo:**
  - Show before/after `CMakeLists.txt` (manual vs. function-based).

---

## Slide 4: Future Improvements

- **Potential enhancements:**
  - Automate `generated_sources` naming to reduce boilerplate.
  - Smarter detection of headers/typesystem files.
  - Better integration with Qt/PySide projects (auto-detect modules).
  - Improved error messages and documentation.
  - Support for more advanced binding scenarios (custom hooks, etc).

---
