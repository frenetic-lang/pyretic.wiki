### match(f=v): match packets whose field f has value v

builtin fields are:
<table>
<tr><td>Policy</td><td>Syntax</td><td>Semantics</td><td>E.G.</td></tr>
<tr><td>match</td><td>match(f=v)</td><td>returns set containing packet if packet's field f matches value, empty set otherwise v</td><td>match(dstmac=MAC('00:00:00:00:00:01'))</td></tr>
<tr><td>modify</td><td>modify(f=v)</td><td>returns set containing copy of packet where field f is set to v</td><td>modify(srcmac=MAC('00:00:00:00:00:01'))</td></tr>
<tr><td>forward</td><td>fwd(a)</td><td>returns set containing copy of packet where outport field is set to a</td><td>fwd(1)</td></tr>
<tr><td>drop</td><td>drop</td><td>returns empty set</td><td>drop</td></tr>
<tr><td>identity</td><td>identity</td><td>returns set containing copy of packet</td><td>identity</td></tr>
<tr><td>flood</td><td>flood()</td><td>returns set containing one copy of packet for each port on the spanning tree</td><td>flood()</td></tr>
<tr><td>parallel composition</td><td>A + B</td><td>returns the union of A's output and B's output</td><td>fwd(1) + fwd(2)</td></tr>
<tr><td>sequential composition</td><td>A >> B</td><td>returns B's output where A's output is B's input</td><td>modify(dstip=IP(10.0.0.2)) >> fwd(2)  match(switch=1) >> flood()</td></tr>
</table>   
e.g.,   
match(srcip=IP("1.1.1.2"))   
match(srcmac=MAC("00:00:00:00:00:01"))   