# Release Notes
[release-notes-html](http://trex-tgn.cisco.com/trex/doc/release_notes.html)


#  How to build TRex

    cd linux_dpdk
    ./b configure  (only once)
    ./b build
Build Output will be in "scripts" folder

## more options
* ./b configure --sanitized 
* ./b configure --gcc6
* ./b configure --no-mlx
* ./b configure --with-ntacc


#  How to build TRex Simulator 

    cd linux
    ./b configure  (only once)
    ./b build
Build Output will be in "scripts" folder

# Resource

[links] (https://trex-tgn.cisco.com/trex/doc/)

# Presentation

[stateless support] (http://www.slideshare.net/HanochHaim/trex-realistic-traffic-generator-stateless-support)

[dpdk 2015 summit] (http://www.slideshare.net/harryvanhaaren/trex-traffig-gen-hanoch-haim)

[video- dpdk 2015 summit](https://www.youtube.com/watch?v=U0gRalB7DOs)

[presentation-html](http://trex-tgn.cisco.com/trex/doc/trex_preso.html)

# Manual

[manual-html](http://trex-tgn.cisco.com/trex/doc/trex_manual.html)

[manual-pdf](http://trex-tgn.cisco.com/trex/doc/trex_book.pdf)

# Download
[latest-pkg](http://trex-tgn.cisco.com/trex/release/latest)

# TRex on your laptop (using VirtualBox OVA)

[manual-html](http://trex-tgn.cisco.com/trex/doc/trex_vm_manual.html)

[manual-pdf](http://trex-tgn.cisco.com/trex/doc/trex_vm_manual.pdf)

# TRex Sandbox 

[Cisco DevNet](https://devnetsandbox.cisco.com/RM/Diagram/Index/2ec5952d-8bc5-4096-b327-c294acd9512d?diagramType=Topology)
# Python API

[Overview](http://trex-tgn.cisco.com/trex/doc/trex_control_plane_design_phase1.html)

[python-html](http://trex-tgn.cisco.com/trex/doc/cp_docs)

# Running regression

In case you did some change in code and/or want to check some new NIC, you can run our regression:
1. Create TRex config file:
    sudo ./dpdk_setup_ports.py -i
2. Run TRex daemon:
    sudo ./trex_daemon_server start
3. Make a copy of directory with setup parameters:
    automation/regression/setups/trex07
4. Update yaml files in that directory if needed
5. Run:
    ./run_regression --cfg ./automation/regression/setups/\<new dir>

 
