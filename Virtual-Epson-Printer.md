Install all prerequisites of the virtual Epson printer with

```
sudo apt install libpng-dev imagemagick libsdl1.2-dev libsdl-image1.2-dev libhpdf-dev
```

Install Git which is necessary get source code from GitHub with

```
sudo apt install git
```

Get the source code of the virtual Epson printer from GitHub with

```
sudo git clone https://github.com/RWAP/PrinterToPDF /usr/local/src/PrinterToPDF
```

Build the virtual Epson printer from the source code with

```
sudo make -C /usr/local/src/PrinterToPDF prefix=/usr/local install
```

Now you can convert `<my_file>` containing Epson printer data into a PDF document placed in `/home/pi/pdf` with

```
printerToPDF -o /home/pi -f font2/Epson-Standard.C16 <my_file>
```

Find more information in the [PrinterToPDF README](https://github.com/RWAP/PrinterToPDF).