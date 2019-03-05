# Simple command executions

* [[continuous_command.py|utilities/continuous_command.py]] : Specify a simple command and keep it running in cycles.
* [[continuous_mpstat.py|utilities/continuous_mpstat.py]] : Run `diagnose sys mpstat` command continuously.
* [[stack_dump.py|utilities/stack_dump.py]] : Keep dumping the stack trace for the process(es) specified by name.

# CPU utilitization

* [[processes_on_cpu.py|utilities/processes_on_cpu.py]] : Match all running processes and the CPU (cores) they are running on.
* [[cputop.py|utilities/cputop.py]] : Similar to `diagnose sys top` output, but more detailed.
* [[inttop.py|utilities/inttop.py]] : Show CPU time spent in various software and hardware interrupts handlers.

# IPSec

* [[ipsec_gateways.py|utilities/ipsec_gateways.py]] : Show changes in `diagnose vpn ipsec gateway list` (ie. IPSec phase1) output.
* [[ipsec_rekeys.py|utilities/ipsec_rekeys.py]] : Show changes in the current number of IKE/IPSEC security associations for each tunnel.
* [[ipsec_ikesa_ipsecsa_counts.py|utilities/ipsec_ikesa_ipsecsa_counts.py]] : Displays the number of added or deleted IPSec SAs (ISAKMP or phase2 tunnels).

# Network

* [[nic_utilization.py|utilization/nic_utilization.py]] : Shows the traffic levels in the interfaces, including NP6 and ISF internal interfaces.
* [[sniffer.py|utilities/sniffer.py]] : Run sniffer on FortiGate that is showing the packets in Wireshark in real-time.

# IPS

* [[ips_traffic.py|utilitization/ips_traffic.py]] : Shows different counters regarding the traffic through each of the IPS engines (independently and summarised).

# Automatic monitoring

* [[script.py|utilities/script.py]] : Use XML files to specify the commands to automatically run in cycles.
* [[debug_output.py|utilities/debug_output.py]] : Long term debug outputs collection that avoids admin session timeout.
