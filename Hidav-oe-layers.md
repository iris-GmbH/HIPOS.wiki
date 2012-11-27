# HidaV OpenEmbedded layers

HidaV currently uses Layers from the Angstrom distribution, the official BSP layers from Intel and Texas Instruments, OE's own base and tools layers, and the Java layer (although this one is currently unused). 

Additionally, we introduce a HidaV "distro" layer heavily based on Angstrom as well as a BSP layer containing our own ti81xx, atom, and kirkwood specific modifications and extensions. There is always room for other BSP layers (meaning other back-end hardware) in this concept. Here's the HidaV Layer stack (w/ layer priority):

<img src="https://docs.google.com/drawings/pub?id=1yPTlIo1zMGI08JkSsOewMNuCU9DnbgZc8BaVUglEn4I&w=784&h=463" />