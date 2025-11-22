# Micro:bit Hello World

My first micro:bit project using C++ to display "Hello World" on the LED screen.

## 🎯 About This Project

This is an introductory project to learn embedded programming with the BBC micro:bit using C++. It demonstrates basic LED matrix display functionality at a lower level than typical block-based programming.

## 🛠️ What I Used

- **Hardware**: BBC micro:bit
- **Language**: C++
- **Build System**: Python-based compiler toolchain
- **Development**: Compiled C++ code to micro:bit .hex format

## 📦 Files in This Project

- `main.cpp` - The C++ source code
- `main.hex` - The compiled micro:bit program ready to flash
- Any additional header files or configuration files

## 🚀 How to Use

### Running the Program
1. Download the `.hex` file from this repository
2. Connect your micro:bit to your computer via USB
3. Drag and drop the `.hex` file onto the MICROBIT drive
4. Watch "Hello World" appear on the 5x5 LED display!

### Building from Source
```bash
# Add your build commands here if you want to share them
# Example:
python build.py
# or whatever command you used to compile
```

## 📚 What I Learned

- Programming micro:bit at the C++ level
- Understanding the compilation process from C++ to .hex
- Working with embedded systems and hardware constraints
- LED matrix programming and display control
- Using Python-based build tools for embedded development

## 💡 Technical Details

The micro:bit features a 5x5 LED matrix. This program uses C++ to directly control the display hardware, providing more control than higher-level abstractions.

## 🔗 Resources

- [BBC micro:bit Official Documentation](https://microbit.org/)
- [micro:bit C++ Runtime Documentation](https://lancaster-university.github.io/microbit-docs/)
- [ARM mbed for micro:bit](https://os.mbed.com/platforms/Microbit/)

---

*My first embedded C++ project - learning hardware programming from the ground up!* 🎉
