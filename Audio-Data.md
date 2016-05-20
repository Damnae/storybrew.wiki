The song's Fast Fourier Transform data can be retrieved using the `GetFft(time)` method from scripts. This will return an array with the default amount of magnitudes ("bars" of a spectrum effect). You can also choose the amount of magnitudes with the `GetFft(time, magnitudes)` method.

![](http://puu.sh/oYIn5/9d8bc24de6.png)

You can find an example of using this to make spectrum effects in [scripts/Spectrum.cs](https://github.com/Damnae/storybrew/blob/master/scripts/Spectrum.cs)