1. Clone git repository

> `cd ~ && git clone https://github.com/tmsundaram/bash-scripts.git`

2. Set KEY_FILE, EMAIL_FROM_NAME, EMAIL_FROM_ID & EMAIL_TO attributes.

> `vi ~/bash-scripts/trading_fetch_rate/fetch_rate.sh`

     * KEY_FILE - Contains list of Metals-API key.
     * EMAIL_FROM & EMAIL_TO - From and To address to use while sending email

3. Install prerequisite libraries

> `apt install bc mailx`

4. Set cron job at desired interval. For example

> `30 5,11 * * * /bin/bash -x ~/git/bash-scripts/trading_fetch_rate/fetch_rate.sh -b INR -m latest -s XAU,XAG >> ~/logs/fetch_rate_debug.log 2>&1`
