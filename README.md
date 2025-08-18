# Ardubat

Visualizations of bat activity over the year using an Arduino bat detector

I built an Arduino bat detector using the ArduBat shield and software from [this site](https://batdetector.freevar.com/ArduBat/), then left it running outside my house for several months.

Bat activity was highest in the summer, and closely matched the period from sunset to sunrise.

![Bat activity over a year](./logo.png)

## Running notes

Copy the data from the SD card to here:

```shell
cp /Volumes/NO\ NAME/DATALOG.TXT ~/projects-workspace/ardubat
```

Convert to CSV:

```shell
python to_csv.py > datalog.csv
```

Then run code in `bats.R` in RStudio to get a plot. I also created an [Observable notebook](https://observablehq.com/d/682fb4043d9dadb7) for a better visualization, including sunset and sunrise times.
