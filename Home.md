## Mandelbrot Set Fractal Generator
**By Matthew Mayor and Christopher Bond**

---

### Low-level Description:
The objective of this project was to create a hardware-based Mandelbrot Set fractal generator using Verilog, deployed on a Cyclone V FPGA. The system calculates and renders fractals on a VGA display, offering interactive controls for zooming and panning.

The fractal computation is performed using a modular design, with separate components for arithmetic calculations, user interface management, and VGA signal generation. The fractal points are computed iteratively based on the formula:

\ z_{n+1} = z_{n}^2 + c \

Where \( z \) and \( c \) are complex numbers, represented in fixed-point 10.22 format. This format provides 10 bits for the integer part and 22 bits for the fractional part, ensuring precision for fractal calculations.

The VGA display logic, based on the University of Toronto’s VGA core, outputs at a resolution of 320x240. Colors are determined by the number of iterations required for points to “escape” the Mandelbrot Set, creating a visually engaging gradient effect.

---

### Basics:
This implementation uses a modular design approach to simplify debugging and future enhancements. The components are split as follows:

1. **Fractal Generator**:
   - Calculates the Mandelbrot Set points using fixed-point arithmetic.
   - Handles iteration counts and escape conditions for each pixel.

2. **VGA Display**:
   - Outputs fractal visuals to a monitor at 320x240 resolution.
   - Maps iteration counts to predefined colors.

3. **User Interface**:
   - Provides controls for zoom, panning, and resetting the fractal view.

The system ensures precision and performance using hardware-optimized multipliers and registers for fixed-point calculations. The design is versatile and could be adapted to other FPGA platforms.

---

### Our Program:
The program implements the Mandelbrot Set fractal generator and offers the following features:

1. **Zooming and Panning**:
   - Users can zoom into specific regions of the fractal using switches \( \text{SW}[2:0] \).
   - Panning is achieved by adjusting horizontal and vertical offsets with switches \( \text{SW}[5:3] \) and \( \text{SW}[8:6] \), respectively.

2. **Reset Functionality**:
   - Pressing \( \text{KEY}[3] \) resets the fractal view to its default zoom level and coordinates.

3. **Real-time Rendering**:
   - The fractal is rendered pixel-by-pixel on the VGA display.
   - Iteration counts determine pixel colors, with a gradient effect based on escape time.

4. **Color Mapping**:
   - The color of each pixel corresponds to the number of iterations required for divergence:
     - Iterations < 5: Black.
     - Iterations 5–7: Blue.
     - Iterations 8–12: Green.
     - Iterations 13–24: Cyan.
     - Iterations > 24: White.

---

### Problems and Solutions:
1. **Precision in Fixed-Point Calculations**:
   - Initial calculations suffered from rounding errors due to limited precision.
   - Solution: Expanded to a 10.22 fixed-point format, ensuring higher accuracy in fractal computation.

2. **Screen Tearing**:
   - During rapid updates, pixels were drawn mid-refresh, causing visible tearing.
   - Solution: Synchronization with the VGA vertical sync signal ensured smooth rendering.

3. **Hardware Resource Utilization**:
   - High-resolution rendering stressed the FPGA’s resources.
   - Solution: Implemented efficient arithmetic units and memory compression techniques to optimize resource usage.

---

### Background:
The Mandelbrot Set is a well-known fractal, defined mathematically by iterative calculations. It exhibits self-similar structures and infinite detail. Our project aims to harness FPGA hardware to visualize this complexity in real time.

This implementation leverages fixed-point arithmetic for efficient computation on hardware, as floating-point units are resource-intensive on FPGAs. The VGA display integration enables users to interact with and explore the fractal.

---

### Useful Tags for Understanding:
- **Fixed-point Arithmetic**:
  - Ensures precise fractal calculations using 10.22 format.
- **VGA Core**:
  - Facilitates rendering by translating pixel data into VGA signals.
- **State Machine**:
  - Manages the computation flow, ensuring efficient resource use.

---

### Protocols and Technologies Used:
1. **VGA Signal Generation**:
   - Configured to 320x240 resolution with 60Hz refresh rate.
2. **Fixed-point Arithmetic**:
   - Used for precise calculations of fractal points.
3. **Switch-based Controls**:
   - Simple hardware interface for user interaction.

---

### Videos and Pictures:
- [Video of the Mandelbrot Generator in Action](https://example.com/mandelbrot-demo)
- [Detailed Setup and Rendering Process](https://example.com/mandelbrot-setup)

---

### Citations:
- **VGA Core Reference**: [University of Toronto VGA Core Documentation](http://www.eecg.toronto.edu/~jayar/ece241_08F/AudioVideoCores/vga/)
- **Fixed-point Arithmetic Guide**: [Fixed-point Numbers and Calculations](https://example.com/fixed-point-guide)

