**Download [Cave Story](http://www.cavestory.org/downloads/cavestoryen.zip) fan Translation and unzip it:**

![cavestory](https://user-images.githubusercontent.com/48249322/118412009-ee581900-b697-11eb-8bbb-fe5735d64bcf.PNG)

**To build the game just need to meet some requeriments:** 

gcc/g++

cmake 2.6+

SDL2-devel

libpng-devel

SDL2_mixer-devel

libjpeg-devel

**Then compile:**

git clone https://github.com/Desbaratat/nxengine-evo.git

cd ./nxengine-evo

mkdir build

cd build

cmake ..

make -j3

**Copy the following into the unzipped Cave Story directory:**

![cave story 2](https://user-images.githubusercontent.com/48249322/118412100-73433280-b698-11eb-8ec0-410cf852de7e.PNG)

**nxextract** and **nxengine-evo** binaries and **data** folder

First time you need to run **nxextract** and check that it finishes without errors, then you only need to run **nxengine-evo** and enjoy!

First time game may not run on ogs, and need to plug keyboard to configure controls.

**Soundtrack options**

To play with the "New" soundtrack, copy the Ogg folder found in Cave Story+ (steam or epic games) to the **data** folder.

To play with the "Remastered" soundtrack, copy the Ogg11 folder.

**Save files and settings.**

/home/odroid/.local/share/nxengine/nxengine-evo/

**Translations**

You can browse [this repository](https://github.com/nxengine/translations/releases) for available translations. Then place in data/Lang folder.

