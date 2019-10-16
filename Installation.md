Installation is simple. Simply download the latest release, put it in a (ideally empty) folder, and it will start downloading dependancies you need for super resolution processing in VapourSynth.

In order, it will download:

* ChaosKing's VapourSynth FatPack, which contained a portable version of Python, GUIs for editing, and a ton of vapoursynth plugins and scripts.
* 7zip, for extracting archives.
* A copy of this very repository.
* Some minor helper packages, like pySmartDl and OpenCV
* A copy of kice's MXnet vapoursynth plugin
* Portable subversion
* The appropriate version of mxnet for your hardware/CUDA version.
* Py
* The VSGAN vapoursynth script for ESRGAN PyTorch models.
* FFMPEG
* And finally, optionally, the script will attempt to audodetect the version of CUDA/cuDNN installed and offer to silently install them for you, if you have a Nvidia GPU This is one of the trickiest requirements for super resolution setups.

With the exception of CUDA and cuDNN, the install is totally portable. If something goes wrong, you can delete the folder the installer created, and run the installer again. Downloads are cached by pip, as well as pySmartDL in the %TEMP% folders, so running the installer a 2nd time shouldn't take to long or use much bandwidth.