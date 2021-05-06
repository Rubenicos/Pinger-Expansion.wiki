To reduce the consumption of Pinger placeholders there is the option to cache the request.

If the IP has already been pinged and the data exists, why should the entire request process be done again?
That is why the option to cache the placeholder request for a certain time is useful.

## How can I do it?
It's simple, just add `_cache` at the final of placeholder.

**For example:**
`%pinger_players_127.0.0.1_cache%` And placeholder response will be cached for a certain time.

## How many time?
On [Pinger configuration](https://github.com/Rubenicos/Pinger-Expansion/wiki#configuration) you can edit how many time (in seconds) the request be cached by default.

If you want to use a custom time just put `_cache:[seconds]` at final.

**For example:**
`%pinger_players_127.0.0.1_cache:10%` Makes the response be cached for 10 seconds.