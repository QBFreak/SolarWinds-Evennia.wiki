# Comms

In addition to the default Evennia comms commands, the following are specific to SolarWinds:

* `=` is an alias for the `Public` channel, and does not require any white space between it and the message:

```
=Hello!
[Public] QBFreak: Hello!
```

* Channel communications are colored, based on the user's `@color` and `@cname` attributes.
   * At present there is no means for a non-admin to change these attributes. See [#5](/QBFreak/SolarWinds-Evennia/issues/5).

* There are a number of pose and similar actions a player can take in a channel, as illustrated below:

```
pub :tests
[Public] QBFreak tests
pub ;toes are cold
[Public] QBFreak's toes are cold
pub 'Somebody I have a message for you
[Public] QBFreak [to: Somebody]: I have a message for you
pub .Hmm, I wonder what's for dinner?
[Public] QBFreak . o O ( Hmm, I wonder what's for dinner? )
```

* Users from SluggyMARE will be pleased to know that `pub.thought` also works.
