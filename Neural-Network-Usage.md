As of now, this installer pulls 2 major backends: 

## ESRGAN

The VSGAN VapourSynth plugin feeds VapourSynth clips into trained PyTorch GAN models, like ESRGAN. Models will need to be manually trained or downloaded, and the "path" argument of the VSGAN function should point towards the directory of yhe model. For detailed usage, see: https://gitlab.com/imPRAGMA/VSGAN/wikis/Usage

The GameUpscale Wiki hosts quite a few specific and general purpose models: https://upscale.wiki/wiki/Model_Database

Note that VSGAN will run on the CPU, but it's _very_ slow. A CPU only version will be installed with AMD and Intel graphics cards.

## MXNet

TODO: add links

WolframRhodium has a huge assortment of pre trained mxnet models in the super resolution repo, ranging from relatively fast ones like IDN, to high quality ones like ESRGAN and ARAN, to models focused on specific artifacts or use cases. Instead of downloading the massive repo and copying arguments into your VapourSynth scripts manually, the process can be automated:

* Double click `_select_neural_networks.bat` 
(WIP)