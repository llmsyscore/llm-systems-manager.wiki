**`llm-systems-influx-setup` stops on a new machine.**
Install both `influxdb@2` and `influxdb-cli`. The plain `influxdb` formula is InfluxDB 3, which does not work with this product. Update the formulas and run the command again.

**`brew tap llmsyscore/tap` fails.**
Update Homebrew (`brew update`), run `brew trust llmsyscore/tap`, and tap again. On a Mac, the agent needs Apple Silicon.

**Start order.**
Start the manager before the alarm engine: `brew services start llm-systems-manager`, then `brew services start llm-systems-alarm-engine`.
