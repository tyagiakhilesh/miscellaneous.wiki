Today I got stumped on this stupid problem. I was playing around with GWT tutorial and trying to learn that. Whenever I launched the application, it was always saying Access denied. I tried to use Rest Easy client on FF. It showed 403 status i.e. Forbidden. That means it did not find the URL. That should have been my clue. But it was not that kind of day it seems.

I thought there is something wrong with my loopback interface. The reason was, I was able to access my application from another computer, using my external IP. But not using 127.0.0.1.

I tried, to check on loopback interface. The interface was indeed present there.
```
sudo vim /etc/sysconfig/network-scripts/ifcfg-lo
```
Then I tried to manually make the interface up as well. Even though I could see that `ifconfig -a` was acutally showing my interface up.
```
sudo ifup lo
```
Then someone pointed me towards IPtable rules. I ended up having these two extra rules as well.
```
sudo iptables -A OUTPUT -o lo -j ACCEPT
sudo iptables -A INPUT -i lo -j ACCEPT
```

But ultimately, when I tried to du `curl -v localhost:8888` I realized the problem was proxy. I checked my firefox settings, it was indeed using system proxy. And that was killing my all day.!!! Man I feel so foolish.
