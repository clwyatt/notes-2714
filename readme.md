# Summary

This repo is the source for a quarto book "Supplementary Notes for ECE 2714: Signals and Systems".

The latest published version is at [https://clwyatt.github.io/notes-2714/](https://clwyatt.github.io/notes-2714/).

# Setup

## Prerequisites

* Make
* TexLive >= 2025
* Ipe (and iperender)
* dvisvgm
* pdftocairo

## Instructions

Note: this project uses python and matplotlib to generate some figures. It is recommended to use a virtual environment to prevent conflicts with any local python installation. 

1. [Install Python 3](https://www.python.org/downloads/) Version 3.10 or newer
2. Setup virtual environment
   * On MacOS and Linux
	 ```
	 python3 -m venv env
	 source env/bin/activate
     python3 -m pip install -r requirements.txt
	 ```
   * On Windows (Powershell)
	 ```
	 py -m venv env
	 env\Scripts\Activate.ps1
     py -m pip install -r requirements.txt
	 ```
3. Install TexLive 2025 or newer
4. Install Ipe
5. [Install Quarto](https://quarto.org/docs/get-started/)
6. [Install Just]() (optional)

# Rendering the notes to html, epub3, and PDF

If you have Just installed, run ``just render``. else:

1. Render the figures
   ```
   make -C figures -j 8 -f Makefile_tikz
   make -C figures -f Makefile_ipe
   ```
2. Render documents
   ```
   quarto render
   ```
   
The site is now in the ``docs`` subdirectory. It can be deployed using GitHub pages or any static hosting solution.

# TODO

* enable accessible PDF generation
* improve building instructions
* create a Dockerfile to make it easier for Windows contributors
* replace few remaining matlab scripts with python and/or C++
* add a quick reference 
* add solved problems for most sections using old problem sets
* add more material to appendix


