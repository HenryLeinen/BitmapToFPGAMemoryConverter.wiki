Welcome to the BitmapToFPGAMemoryConverter wiki!

This little helper application will convert bitmap files (BMP, JPEG, GIF, PNG) into block memory initialization files for XILINX (COE file) or ALTERA (HEX file).

You can use the possibility to apply some Gamma correction also.

The main purpose of the application was to provide some initialization data for an RGB LED Panel project I did with FPGAs.

Please note that the application is not yet fully finished. The target bit depth functionality is not yet implemented (and I also do not know whether I really want to complete that part of the implementation). Depends on whether it will be useful or not. For now I can live with the default R8G8B8 implementation.

Another extension could be to allow the conversion into an alternate color-model.