### match(f=v): match packets whose field f has value v
Built-in fields are:
<table>
<tr><td>FIELD</td>                  <td>TYPE</td>            <td>EXAMPLE</td><td>NOTES</td></tr>
<tr><td>switch</td>                 <td>int</td>            <td>4</td>   <td></td></tr>
<tr><td>inport</td>                 <td>int</td>             <td>3</td>   <td></td></tr>
<tr><td>outport</td>                <td>int</td>             <td>2</td>   <td></td></tr>
<tr><td>srcmac    </td><td>             EthAddr       </td><td>      EthAddr('00:00:00:00:00:01') </td><td></td></tr>  
<tr><td>dstmac    </td><td>             EthAddr       </td><td>      EthAddr('00:00:00:00:00:03') </td><td></td></tr>  
<tr><td>srcip     </td><td>             IPAddr or string   </td><td>    IPAddr('10.0.1.1'), '10.0.0.0/24'   </td><td></td></tr>
<tr><td>dstip      </td><td>            IPAddr or string     </td><td>  IPAddr('10.0.1.2'), '10.0.0.1/24'</td><td></td></tr>   
<tr><td>tos          </td><td>          int    </td><td>         0   </td><td></td></tr>
<tr><td>srcport      </td><td>          int     </td><td>        80   </td><td rowspan=2>Requires the ethtype and protocol to be set</td></tr>
<tr><td>dstport      </td><td>          int    </td><td>         8080  </td></tr> 
<tr><td>ethtype       </td><td>         int    </td><td>         1   </td><td></td></tr>
<tr><td>protocol    </td><td>           int     </td><td>        17   </td><td></td rowspan=2>Requires the ethtype to be set</tr>
<tr><td>vlan_id     </td><td>           int      </td><td>       0   </td><td></td></tr>
<tr><td>vlan_pcp      </td><td>         int     </td><td>        0   </td><td></td></tr>
</table>   

Examples:
```
from pyretic.core import packet
match(srcip=IPAddr("1.1.1.2"))
match(srcip="1.1.1.0/24"))
match(srcmac=EthAddr("00:00:00:00:00:01"))   
match(switch=4)
match(dstport=8080, ethtype=packet.IPV4, protocol=packet.TCP_PROTO)
```

match also supports multiple field value pairs seperated by a comma - e.g.,
```
match(switch=4, srcmac=MAC("00:00:00:00:00:01"))
```
which means exactly the same thing as
```
match(switch=4) & match(srcmac=MAC("00:00:00:00:00:01"))
```
Standard boolean logic applies here:
```
# Anything not in the 10.0.0.0-10.255.255.255 subnet
~match(srcip='10.0.0.0/8')
# Anything in one of these private subnets
match(srcip='10.0.0.0/8') | match(srcip=192.168.0.0/16)
# From localhost to localhost
match(srcip='127.0.0.0/8') & match(dstip='127.0.0.0/8')
# Or:
match(srcip='127.0.0.0/8', dstip='127.0.0.0/8')
```