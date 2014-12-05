Changes to the network topology are one of the most fundamental sources of dynamism.  Consequently, all dynamic policies have a `set_network` method which is automatically called by the runtime every time the network changes.  By overriding this method, dynamic policies can access the updated network and its associated topology.  Below is a simplified version of Pyretic's `flood` policy that recalculates the minimum spanning tree each time `set_network` is called and updates its internal policy to flood on that minimum spanning tree.

    class flood(DynamicPolicy):
        """
        Policy that floods packets on a minimum spanning tree, recalculated
        every time the network is updated (set_network).
        """
        def __init__(self):
            self.mst = None
            super(flood,self).__init__()

        def set_network(self, network):
             updated_mst = Topology.minimum_spanning_tree(network.topology)
             self.policy = parallel([
                 match(switch=switch) >>                    
                 parallel(map(xfwd,ports))
                 for switch,ports 
                 in self.mst.switch_with_port_ids_list()])
                
The following videos provide additional examples and details as to how the Pyretic runtime implements this feature:
* [An example that uses the topology to flood over a minimum spanning tree](http://youtu.be/hq7L4davQy8?t=59m25s) 
* [An example that introduces the topology/network object and shows how to print it](http://youtu.be/hq7L4davQy8?t=46m25s) 
* [An in-depth dive into runtime support for network/topology access](http://youtu.be/7BwK21BCZvI)

### Back: [Dynamic Policies](https://github.com/frenetic-lang/pyretic/wiki/Dynamic-Policies)