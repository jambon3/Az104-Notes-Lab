- NSG flow logs = Record network traffic.
- IP flow verify = Check whether traffic is allowed or denied.
- Next hop = Troubleshoot routing.
- Traffic analytics = Visualize and analyze traffic patterns.

  Azure Network Watcher – Network Monitoring and Troubleshooting

Question 1

You have an Azure subscription named TDSub1.

You need to assess your network infrastructure using Azure Network Watcher.

You must perform the following activities:

Capture information about IP traffic going to and from a Network Security Group (NSG).

Diagnose connectivity issues to or from an Azure virtual machine.

Correct Answers

Activity

Azure Network Watcher Feature

Capture information about IP traffic going to and from an NSG

NSG flow logs

Diagnose connectivity issues to or from an Azure VM

IP flow verify

Explanation

1. NSG Flow Logs

Records information about IP traffic flowing through Network Security Groups.

Captures inbound and outbound traffic.

Helps administrators understand network traffic patterns.

Useful for security monitoring and network troubleshooting.

2. IP Flow Verify

Checks whether a specific network packet is allowed or denied by NSG rules.

Helps identify which security rule is responsible for allowing or blocking traffic.

Used to troubleshoot connectivity issues involving Azure virtual machines.

Other Network Watcher Features

Feature

Purpose

NSG flow logs

Records inbound and outbound network traffic.

IP flow verify

Determines whether traffic is allowed or denied by NSG rules.

Next hop

Identifies the next hop for traffic leaving a virtual machine.

Traffic analytics

Analyzes and visualizes network traffic patterns using flow log data.

AZ-104 Exam Notes

Remember these distinctions:

NSG flow logs = Record network traffic.

IP flow verify = Check whether traffic is allowed or denied.

Next hop = Troubleshoot routing.

Traffic analytics = Analyze and visualize network traffic.

Exam shortcut: If the question asks you to capture traffic, think NSG flow logs. If it asks whether a packet is allowed or denied, think IP flow verify.
