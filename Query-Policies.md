In traditional OpenFlow programs, collecting traffic statistics involves installing rules (so that byte and packet counters are available), issuing queries to poll these counters, parsing the responses when they arrive, and combining counter values across multiple rules.
In Pyretic, network monitors are just another simple type of policy that may be conjoined to any of the other policies seen so far. The table below shows several different kinds of monitoring policies available in Pyretic, including policies that monitor raw packets, packet counts, and byte counts. The forwarding behavior of these policies is the same as a policy that drops all packets.

<table>
<tr><td align="left"><b>Syntax</b></td><td align="left"><b>Summary</b></td></tr>
<tr><td align="left"><tt>packets(<br />
                         &nbsp;limit=n,<br />
                         &nbsp;group_by=[f<sub>1</sub>,f<sub>2</sub>,...])
                         </tt></td>
<td align="left">callback on every packet received<br />
  for up to <tt>n</tt> packets identical<br />
  on fields <tt>f<sub>1</sub>,f<sub>2</sub>,...</tt>
</td></tr>
<tr><td align="left"><tt>count_packets(<br />
                         &nbsp;interval=t,<br />
                         &nbsp;group_by=[f<sub>1</sub>,f<sub>2</sub>,...])
                         </tt></td>
<td align="left">count every packet received<br />
callback every <tt>t</tt> seconds<br />
providing count for each group
</td></tr>
<tr><td align="left"><tt>count_bytes(<br />
                         &nbsp;interval=t,<br />
                         &nbsp;group_by=[f<sub>1</sub>,f<sub>2</sub>,...])
                         </tt></td>
<td align="left">count every byte received<br />
callback every <tt>t</tt> seconds<br />
providing count for each group
</td></tr></table>

For example, a programmer may create a new query for the first packet arriving from each unique source IP
```
 Q = packets(limit=1,group_by=['srcip'])
```
and restrict it to web-traffic requests (i.e., packets destined to TCP port 80):
```
 match(dstport=80) >> Q
```
To print each packet that arrives at Q, the programmer registers a callback routine to handle Q's callback,
```
 def printer(pkt):
   print pkt

 Q.register_callback(printer)
```
The runtime system handles all of the low-level details of supporting queries-installing rules, polling the counters, receiving the responses, combining the results as needed, and composing query implementation with the implementation of other policies. For example, suppose the programmer composes the example monitoring query with a routing policy that forwards packets based on the destination IP address. The runtime system ensures that the first TCP port 80 packet from each source IP address reaches the application's printer routine, while guaranteeing that this packet (and all subsequent packets from this source) are forwarded to the output port indicated by the routing policy.

#### Note
When using proactively compiled counting queries in mininet with OpenVSwitch, it is possible that counts are under-reported when the network policy changes too fast. This is because [counters may not be updated frequently enough](http://comments.gmane.org/gmane.linux.network.openvswitch.general/5446) for switch rules that change too fast, resulting in the polled flow counters not accounting for all traffic processed by those rules.

### Back: [Language Basics](https://github.com/frenetic-lang/pyretic/wiki/Language-Basics) / Next: [Dynamic Policies](https://github.com/frenetic-lang/pyretic/wiki/Dynamic-Policies)