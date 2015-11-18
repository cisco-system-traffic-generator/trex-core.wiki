#  How to build

    cd linux_dpdk
    ./b configure  (only once)
    ./b build
Build Output will be in "scripts" folder

**NOTE:**
DPDK building needs SSE3/SSE4.x instruction set support and you might get a Build Error similar as follows,

"In file included from ../../src/dpdk_lib18/librte_pmd_ixgbe/ixgbe_rxtx_vec.c:41:0:
/usr/lib/gcc/x86_64-linux-gnu/4.8/include/tmmintrin.h:31:3:** error: #error "SSSE3 instruction set not enabled"**
 **# error "SSSE3 instruction set not enabled"**
../../src/dpdk_lib18/librte_pmd_ixgbe/ixgbe_rxtx_vec.c: In function ‘_recv_raw_pkts_vec’:

SSE3/SSE4.x should be present/enabled in you PC by default, except 
* 1.If its an age old PC 
* 2.Its a VM without SSE3/SSE4.x enabled.

Suggestions:
* For 1. 
Google your CPU for SSE3/SSE4.x support, else try Qemu-kvm(it has capability to emulate those instruction sets,Mind you! It will impact performance of the VM ,if emulated)

* For 2.
The below steps will help only when using Qemu-Kvm or Oracle VBox

**Qemu-Kvm:**
    When creating VM add flag "**-cpu host**", This will pass all the know instruction sets known to the Host and also the instruction sets that Qemu can emulate to the Guest VM.
To pass only required features to the guests
[KVM CPU TUNING](http://wwwhttps://github.com/cisco-system-traffic-generator/trex-core/wiki/Home/_edit#.linux-kvm.org/page/Tuning_KVM)

**Oracle-VBox:**
          Enable CPU flags (SSE 4.1 / SSE 4.2) in VirtualBox virtual machine. To provide SSE 4.1 / SSE 4.2 support to guest OS, the host CPU has to support these instruction sets. Starting with Oracle VirtualBox 4.3.8, it is possible to enable these instructions for certain guest OSes using the following commands:

   $ VBoxManage setextradata "VM name" VBoxInternal/CPUM/SSE4.1 1

   $ VBoxManage setextradata "VM name" VBoxInternal/CPUM/SSE4.2 1

[Deploy DPDK in OracleVBOX](http://plvision.eu/blog/deploying-intel-dpdk-in-oracle-virtualbox/)

# Presentation

[dpdk 2015 summit] (http://www.slideshare.net/harryvanhaaren/trex-traffig-gen-hanoch-haim)

[video- dpdk 2015 summit](https://www.youtube.com/watch?v=U0gRalB7DOs)

[presentation-html](http://trex-tgn.cisco.com/trex/doc/trex_preso.html)

# Manual

[manual-html](http://trex-tgn.cisco.com/trex/doc/trex_manual.html)

[manual-pdf](http://trex-tgn.cisco.com/trex/doc/trex_book.pdf)

# Download
[latest-pkg](http://trex-tgn.cisco.com/trex/release/latest)

# TRex on you laptop (using VirtualBox OVA)

[manual-html](http://trex-tgn.cisco.com/trex/doc/trex_vm_manual.html)

[manual-pdf](http://trex-tgn.cisco.com/trex/doc/trex_vm_manual.pdf)

# Python API

[python-html](http://trex-tgn.cisco.com/trex/doc/cp_docs)
 
