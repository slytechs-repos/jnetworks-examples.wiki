# [RetransmitFileExample.java](https://github.com/slytechs-repos/jnetworks-examples/blob/main/src/main/java/com/slytechs/jnetworks/api/examples/RetransmitFileExample.java) Documentation

## Overview

The `RetransmitFileExample.java` program demonstrates how to retransmit network packets from a PCAP file using the jNetWorks SDK. The jNetWorks SDK is compatible with PCAP, Napatech SmartNIC, and Intel's DPDK drivers and hardware, enabling high-performance packet processing and transmission. This program reads packets from a PCAP file (`capture.pcap`), copies them to a transmit buffer, and retransmits them over a network interface, synchronizing the transmission clock with the first packet's timestamp to preserve timing accuracy.

This documentation provides a detailed explanation of the program flow, the purpose of each step, and how the jNetWorks SDK simplifies packet retransmission. The program leverages a Java-based API to abstract low-level network operations, making it suitable for developers working with high-speed network interfaces.

## Prerequisites

- **jNetWorks SDK**: The program requires the jNetWorks SDK, which provides libraries for packet processing and transmission.
- **Network Interface**: A compatible network interface, such as a Napatech SmartNIC or Intel DPDK-supported hardware, must be available and configured.
- **Host Buffers**: The system must have sufficient transmit (TX) host buffers configured to support high-speed transmission.
- **Input PCAP File**: A valid PCAP file (`capture.pcap`) containing packets to retransmit must exist and be readable.
- **Java Environment**: A Java runtime environment compatible with the jNetWorks SDK.
- **File Permissions**: The program requires read permissions for the input PCAP file.

## Program Flow and Detailed Explanation

The `RetransmitFileExample.java` program follows a structured flow to initialize the jNetWorks SDK, read packets from a PCAP file, prepare them for transmission, and retransmit them over a network interface. Below is a step-by-step breakdown of the program.

### 1. **Initialize the jNetWorks SDK**

```java
try (NetWorks networks = new PcapWorks()) {
```

- **Purpose**: Initializes the jNetWorks SDK, preparing the library for network operations.
- **Code Details**: The `PcapWorks` class (implementing `NetWorks`) is instantiated within a try-with-resources block, ensuring proper resource cleanup when the program exits.
- **Functionality**: This step sets up the SDK to interact with compatible hardware (e.g., Napatech SmartNIC or Intel DPDK-supported devices) and prepares the environment for packet transmission.

### 2. **Create File and Transmit Buffers**

```java
FileBuffer fileBuffer = networks.createFileBuffer("file-buffer-%s");
TransmitBuffer txBuffer = networks.createTxBuffer("transmit-buffer-%d");
```

- **Purpose**: Allocates buffers for reading packets from the PCAP file and preparing them for transmission.
- **Code Details**:
  - `createFileBuffer("file-buffer-%s")`: Creates a `FileBuffer` to store packet segments read from the PCAP file. The `%s` placeholder allows for dynamic naming.
  - `createTxBuffer("transmit-buffer-%d")`: Creates a `TransmitBuffer` to hold packet segments for transmission. The `%d` placeholder supports numeric indexing.
- **Functionality**: These buffers are optimized for high-performance operations, leveraging the SDK’s compatibility with advanced network hardware to handle large packet volumes efficiently.

### 3. **Open File Capture and Transmitter**

```java
try (NetFileCapture fileCapture = networks.openFile(filename, fileBuffer);
        NetTransmit transmitter = networks.openTransmit(txBuffer)) {
```

- **Purpose**: Opens a file capture session to read the PCAP file and a transmitter to send packets over the network.
- **Code Details**:
  - `openFile(filename, fileBuffer)`: Opens the PCAP file (`capture.pcap`) and associates it with the `fileBuffer` for reading packet segments.
  - `openTransmit(txBuffer)`: Initializes a `NetTransmit` session to send packets from the `txBuffer` over a network interface.
- **Functionality**: The try-with-resources construct ensures that both the file capture and transmitter are closed automatically, preventing resource leaks. The transmitter is configured to work with compatible hardware for efficient packet transmission.

### 4. **Start the Transmitter**

```java
transmitter.start();
```

- **Purpose**: Activates the transmitter to begin sending packets from the transmit buffer.
- **Code Details**: The `start` method prepares the `NetTransmit` object to process and send packets as they are released to the `txBuffer`.
- **Functionality**: This step initializes the transmission pipeline, ensuring that packets are sent in a timely manner, leveraging the SDK’s high-performance capabilities.

### 5. **Process and Transmit Packet Segments**

```java
boolean firstPacket = true;

while (fileCapture.hasRemaining()) {
    FileSegment fileSegment = fileBuffer.take();
    NetSegment txSegment = txBuffer.take();

    // Copy the segment into the TX buffer
    txSegment.put(fileSegment)
            .flip(); // Flip position/limit for transmission

    // Synchronize transmission clock on the first packet and preserve IFG
    if (firstPacket) {
        firstPacket = false;

        Packet packet = txSegment.getPacket(0); // Get first packet
        if (packet.descriptor() instanceof TxAttributes txPacket) {
            txPacket.setSynchronizeClockWithTimestamp(true);
            txPacket.setTransmitImmediately(false);
        }
    }

    // All packets transmitted on release in txSegment
    txBuffer.release(txSegment);

    // We no longer need this file segment, ready for next
    fileBuffer.release(fileSegment);
}
```

- **Purpose**: Reads packet segments from the PCAP file, copies them to the transmit buffer, configures timing for the first packet, and releases segments for transmission.
- **Code Details**:
  - `fileCapture.hasRemaining()`: Checks if there are more segments available in the PCAP file.
  - `fileBuffer.take()`: Retrieves a `FileSegment` (a collection of packets) from the file buffer.
  - `txBuffer.take()`: Allocates a `NetSegment` from the transmit buffer for transmission.
  - `txSegment.put(fileSegment).flip()`: Copies the file segment’s data to the transmit segment and prepares it for transmission by flipping the buffer’s position and limit.
  - **First Packet Handling**:
    - `firstPacket` flag: Ensures the first packet is processed only once.
    - `txSegment.getPacket(0)`: Retrieves the first packet in the segment.
    - `packet.descriptor() instanceof TxAttributes`: Checks if the packet’s descriptor supports transmission attributes.
    - `setSynchronizeClockWithTimestamp(true)`: Synchronizes the transmission clock with the packet’s timestamp to maintain accurate timing.
    - `setTransmitImmediately(false)`: Preserves inter-frame gaps (IFG) to avoid immediate transmission, respecting original packet timing.
  - `txBuffer.release(txSegment)`: Releases the transmit segment, triggering its transmission over the network.
  - `fileBuffer.release(fileSegment)`: Releases the file segment, freeing its memory for reuse.
- **Functionality**: This loop efficiently processes and retransmits packet segments, ensuring accurate timing for the first packet and leveraging the SDK’s compatibility with high-performance hardware. The synchronization step is critical for applications requiring precise packet timing, such as network testing or replay.

### 6. **Resource Cleanup**

```java
} // Close file capture and transmitter
```

- **Purpose**: Closes the file capture session and transmitter, releasing all associated resources.
- **Code Details**: The try-with-resources block automatically closes the `NetFileCapture` and `NetTransmit` objects when the block exits.
- **Functionality**: This ensures proper cleanup, preventing resource leaks and maintaining system stability.

## Key Features and Capabilities

The `RetransmitFileExample.java` program highlights several key features of the jNetWorks SDK:

- **High-Performance Transmission**: The SDK supports high-speed packet transmission, optimized for Napatech SmartNIC and Intel DPDK-compatible hardware.
- **PCAP Compatibility**: The program reads standard PCAP files, ensuring compatibility with files generated by tools like Wireshark or the jNetWorks SDK’s capture utilities.
- **Precise Timing Control**: The ability to synchronize the transmission clock with packet timestamps and preserve inter-frame gaps supports accurate packet replay.
- **Simplified API**: The Java-based, object-oriented API abstracts low-level details like buffer management and hardware interaction, making it easy to configure and manage transmission sessions.
- **Resource Management**: Try-with-resources ensures automatic cleanup, reducing the risk of memory leaks or unclosed resources.

## Usage Notes

- **Input File**: The program reads from `capture.pcap`. Ensure the file exists and contains valid PCAP data.
- **Timing Synchronization**: The first packet’s timestamp is used to synchronize the transmission clock. Adjust `setTransmitImmediately` or other `TxAttributes` for different timing behaviors.
- **Buffer Naming**: The `%s` and `%d` placeholders in buffer names allow for dynamic naming. Customize these as needed for specific use cases.
- **Performance Considerations**: Ensure sufficient transmit buffer memory and system resources for high-speed transmission.
- **Error Handling**: The program handles `FileNotFoundException`, `NetException`, and `InterruptedException`. In production code, implement additional error handling as needed.

## Example Output

The program retransmits all packets from `capture.pcap` over a network interface, preserving the timing of the first packet and maintaining inter-frame gaps. The transmitted packets can be captured by another device or analyzed using a network monitoring tool to verify correctness.

## Conclusion

The `RetransmitFileExample.java` program showcases the jNetWorks SDK’s ability to perform high-performance packet retransmission from a PCAP file. Compatible with PCAP, Napatech SmartNIC, and Intel DPDK drivers and hardware, the SDK enables efficient packet processing and transmission with precise timing control. The program’s clear flow—initialization, buffer creation, file reading, transmission, and cleanup—demonstrates how to leverage the SDK’s features for network testing, replay, or simulation applications.

For more details, refer to the jNetWorks SDK documentation. To extend this example, consider adding custom packet filtering, modifying transmission attributes, or integrating with other SDK features like real-time packet analysis.