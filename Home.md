# **ECE287 Project: Mandelbrot Set Fractal Generator**
By Christopher Bond and Matthew Mayor

### Low-Level Description:

Our project is a Mandelbrot Set fractal generator implemented in Verilog and designed to run on a Cyclone V FPGA. The generator calculates and displays fractals on a monitor using VGA output. Users can explore the fractal by zooming, panning, and resetting the display with on-board controls.

The system is designed to handle complex fractal calculations in hardware. Each point in the fractal is determined using the iterative formula:

z_(n+1) = z_n^2 + c

Here, z is a complex number represented by its real (a) and imaginary (b) components, which are calculated separately to simplify the hardware implementation. The input c is derived from the pixel's position in the complex plane.

The VGA display logic, based on the University of Toronto’s VGA core, is configured for a resolution of 320x240. It handles the generation of sync signals and converts pixel data into the proper format for VGA output. Colors are assigned based on the number of iterations required for each point to "escape" the Mandelbrot Set.

The project workflow is as follows:  
**Fractal Calculation**: The FPGA calculates each pixel's membership in the Mandelbrot Set.  
**VGA Output**: Results are rendered on VGA monitor after pressing key[3].  
**User Controls**: Switches adjust zoom and pan parameters, while a reset button regenerates the fractal.  

All Verilog code, including fractal computation and VGA handling, is compiled and programmed to the FPGA using Intel Quartus. This project demonstrates how hardware can be leveraged for complex mathematical visualizations.

### Basics:
This game engine provides developers with an easy-to-use tool to create two-dimensional games in Verilog, specifically designed for Altera DE1-SoC boards but easily adaptable to other FPGAs. It includes multiple libraries that can also be used independently for other projects, allowing developers to pick and choose the features they need.

A key guideline is to avoid directly modifying the I8Verilog_main.v file, as it will be overwritten whenever the "PowerPointToVerilog" compiler is rerun. Images saved into RAM use a 5-bit per color format, with an additional bit indicating transparency (16 total bits per pixel). The compiler automatically compresses standard 8-bit color to 5-bit color for memory efficiency. It also supports scaling pictures, which further optimizes memory usage.

If you have any questions, feel free to contact:

Matthew Mayor: mayormj@miamioh.edu
Christopher Bond: bondcj2@miamioh.edu