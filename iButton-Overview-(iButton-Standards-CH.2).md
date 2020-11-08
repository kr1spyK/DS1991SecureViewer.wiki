### Chapter 2:  Product Overview
# I. Common Features
### A. Mechanics  
The iButton MicroCan is 16.3 mm in diameter. There are two standard thicknesses: 3.1 mm and 5.9 mm. Devices that are powered by the master via the data line (parasite–powered) are available in both package types. All other devices are available in the 5.9 mm MicroCan only. Figure 2–1 shows the mechanical outlines of both versions. Since the lid of either MicroCan is the same,both can use the same probe. The flange at the bottom of the MicroCan allows for flexible mounting. Further details of iButton mechanics are found in Chapter 3.
### B. Electrical Behavior 
Other features common to all iButtons are the serial 1–Wire protocol, presence detect, and communication in discrete time slots. These electrical details are discussed in Chapter 4.
### C. ROM Registration Number
A laser–programmed ROM–section, containing a 6–byte device–unique serial number, a one–byte family code, and a CRC verification byte, is also common to all iButtons. Details about the CRC are found in Chapter 5.  
**C.1. Family Code**  
The family code is a type–specific value that references the device’s functionality and capacity. The lower seven bits of the family code indicate the device type; the most significant bit of the family code is used to flag custom-er–specific versions. Thus 128 different standard devices can be coded.  
**C.2. Serial Number**  
The 48–bit (6–byte) serial number can represent any decimal number up to 2.81*10^14. If 1000 billion (1.0 *10^12) devices of the same family code were produced per year, this number range would be sufficient for 281 years. In addition there are 128 family codes available.If the most significant bit of the family code is set, the device’s functionality is still the same as that of the standard device, but the serial number follows special rules.