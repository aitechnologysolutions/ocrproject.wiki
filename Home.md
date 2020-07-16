# :sparkles: **Welcome to the ocrproject wiki!** :sparkles:

### Making the code to work:-
_as on 16-07-2020 this wiki will help you setting up things in Windows Environment and Anaconda 3 for Python_
***
1. Setting up the Environment. <br>
> Install latest version of Tesseract as on this wiki version was **tesseract v5.0.0-alpha.20200328**  <br>
> Install pillow   (pillow version  should be 7.0.0)  <br>
`pip install pillow`  <br>
> opencv-python  (version should be 4.3.0.3.6)   <br>
`pls install opencv-python`  <br>
> Install pytesseract <br>
`pip install pytesseract`  <br> 
> Update your Environment Variables <br>
post Tesseract installation ensure that PATH environment variable is set to C:\Program Files\Tesseract-OCR" folder (this is your installation folder) <br>

2. Test the Environment before jumping into the code. <br>
> Open a Command prompt and type  <br>
`tesseract --version`  <br>
> It should print the version information similar to this based on the version you choose to install... <br>
```bash
tesseract v5.0.0-alpha.20200328
 leptonica-1.78.0
  libgif 5.1.4 : libjpeg 8d (libjpeg-turbo 1.5.3) : libpng 1.6.34 : libtiff 4.0.9 : zlib 1.2.11 : libwebp 0.6.1 : libopenjp2 2.3.0
 Found AVX2
 Found AVX
 Found FMA
 Found SSE
 Found libarchive 3.3.2 zlib/1.2.11 liblzma/5.2.3 bz2lib/1.0.6 liblz4/1.7.5
 Found libcurl/7.59.0 OpenSSL/1.0.2o (WinSSL) zlib/1.2.11 WinIDN libssh2/1.7.0 nghttp2/1.31.0
```
> Above command should work only then our project will work . <br>

