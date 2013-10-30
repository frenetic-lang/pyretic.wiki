Run Pyretic from the command line using `pyretic.py`, e.g., 

    $ pyretic.py pyretic.modules.mac_learner

Our typical mininet workflow on the Pyretic VM uses [`screen`](http://www.gnu.org/software/screen/)
   
    $ screen -S test 

from within screen `ctrl-a ctrl-c` opens a second screen (`ctrl-a, ctrl-a` toggles between the two). In one screen run mininet, in the other run the pyretic. (TIP: start pyretic first for quicker hookup w/ mininet) Each example file in pyretic/pyretic/examples contains instructions regarding mininet setup and testing.

### Next: [Main Method](https://github.com/frenetic-lang/pyretic/wiki/main-method)