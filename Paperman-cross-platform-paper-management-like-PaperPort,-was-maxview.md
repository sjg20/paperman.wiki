This is a document management program similar to PaperPort in aim. It allows scanning of paper into directories quickly and easily with a thumbnail/desktop view. Maxview decodes .max files and can convert them to PDF.

## Screenshots

Showing four columns: the directory structure, the paper stacks for a directory, the pages for that stack and a close-up of one page

![All columns](https://github.com/sglass68/paperman/blob/master/doc/all.png)

![Screenshot 1](https://a.fsdn.com/con/app/proj/maxview/screenshots/63815.jpg)

![Screenshot 2](https://a.fsdn.com/con/app/proj/maxview/screenshots/63819.jpg/182/137)

![Screenshot 2](https://a.fsdn.com/con/app/proj/maxview/screenshots/18156.jpg/182/137)

## Videos

[Stacking / scanning](https://drive.google.com/open?id=0B7WYZbZ9zd-3RFVZTDdZakFzYWM)

## Building

The packages are out of date, but building on a Debian/Ubuntu from source should be easy:

Install pre-requisites:
`apt-get install autotools-dev libqt4-dev cmake libtiff4-dev qt4-dev-tools libsane-dev libpoppler-qt4-dev cdbs g++ libpodofo-dev git`

Install pre-requisites for qt5:
`apt install autotools-dev qtbase5-dev cmake libtiff-dev qttools5-dev-tools libsane-dev libpoppler-qt5-dev cdbs g++ libpodofo-dev git`

Go to a fresh directory:
`cd /some/dir`

Get the source:
`git clone git://github.com/sglass68/paperman`

`cd paperman`

Build it:
`./configure`

`make`

Run it:
`./paperman /path/to/paper`

(not sure you need autotools-dev and cdbs)