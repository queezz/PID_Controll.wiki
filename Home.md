
# 1. Data flow from sensor to file

In the `Worker` thread, `worker.py` class from `customTypes.py` has method `getCalcValue` for each type of  signal, which calls a method to convert signal into data.



`customTypes.py`:

```python
def getCalcValue(self, data: float):
    if self == self.PLASMA:
        # TODO: calc
        return data
    elif self == self.TEMPERATURE:
        return calcTemp(data)
    elif self == self.PRESSURE1:
        return data
    elif self == self.PRESSURE2:
        return calcPfePres(data)
    else:
        return data
```


## Pressure from Ionization Gauge Vacuumeter

`IGmode` and `IGrange` determine log or normal scale, as well as the multiplier for normal scale. A set method is defined in the `worker.py`. The mode will be sent to `getCalcValue` method, which has to call `calcIGPressure` method with this parameters.

# 2. Upgrade dataflow

<p>
Instead of one worker per measured signal, the workflow must be upgraded so that there is one worker per sensor. The ADC converter has multiple channels, presently - 32. The channel list to read data from, channel names, and the sampling rate must be defined before starting such worker. 
</p>

<p>
Different sensors will have different sampling rates, this should be addressed when the data is saved. Maybe save one file per sensor (per worker).
</p>