# Overview

A ham radio contest log program that features a software-defined radio (SDR) bandscope. The program is written using Qt and is dual-platform, running in Linux and Windows.


# Features

  * Two-radio (SO2R) support. Headphone and radio switching via parallel port
  * Uses hamlib for radio communications
  * Currently supports soundcard based SDR interfaces (Softrock, etc). Requires 96 KHz stereo soundcard
  * CW generation via Winkey


# Screenshots

## Main program window (V1.0.0)


Supports two radios (SO2R). Here just one radio is on:


[[images/screenshot-main.png]]

## Bandmap (V1.0.0)

The bandmap is  integrated with SDR spectrum. Dupes are color-coded, making potential new stations easy to identify. Note that this program does not decode any CW, that is up to the operator.

![http://so2sdr.googlecode.com/hg/img/screenshot-bandmap.png](http://so2sdr.googlecode.com/hg/img/screenshot-bandmap.png)

## V1.1.6 in IARU contest 2011

Here I am running on 14 MHz (left bandmap) and doing S&P on the 21 MHz (right bandmap).
At this point I have worked almost all the stations I can hear/see on 21 MHz--red/magenta signals are previously worked stations.
No, I didn't work zone 88, that was a typo! For some reason the heading on the right bandmap is incorrect.

![http://so2sdr.googlecode.com/hg/img/iaru-2011.jpg](http://so2sdr.googlecode.com/hg/img/iaru-2011.jpg)


---


Torsten Clay N4OGW (email: so2sdr at gmail com)