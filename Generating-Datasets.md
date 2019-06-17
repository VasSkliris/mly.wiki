Now that you have your injections at place you can create your first datasets. First I want to introduce the three modes of noise, or noise types that are implemented in the generators.  

### Modes of noise
**Optimal** is noise that the spectrum is following the characteristic PSD curve of every detector. This curve is a very simple smooth line. What that mode does is that loads that smooth curve in the frequency domain and adds gaussian perturbations to every frequency which makes it noisy in different ways each time. This mode is useful when you start playing with your networks because it has the same behaviour all the time. When you whiten this noise it will always give you back pure white noise. You can have no scientific results by using that noise for testing because it is not realistic.

**Real** is pure band-passed noise from the detectors. To use that you have to have segments from the detectors in the `ligo_noise`. For more information about how to organise the detector noise segments see the [Detector noise](https://github.com/VasSkliris/mly/wikid/Detector-noise-segments). Real noise is the only type of noise you can use so that you scientific results with your networks. Although you will soon see that the amount of data available are not enough for our needs. For that reason we use [time shifts](https://github.com/VasSkliris/mly/wiki/Time-shifts) (or lags).

### Generator functions
The two core generator functions are two:
* `data_generator_inj(parameters ,length ,fs ,size , arg*)`
* `data_generator_noise(noise_type,length ,fs ,size, arg*)`

The




**Sudo real** is a combination of optimal and real modes. To use that you have to have segments from the detectors in the `ligo_noise`. In this case the algorithm uses a real noise segment and calculates the PSD of the real noise. Based on that PSD it creates gaussian noise in the frequency domain and transforms it pack to the time domain. This way a real PSD can be used more that one time. This mode of noise is useful for creating bigger datasets with limited amount of real data. Again though you can have no scientific results by using that noise for testing because it is not realistic.
