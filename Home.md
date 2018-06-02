# _**CMMi**_

CMM stand for Capability Maturity Model and SEI CMM's 5 Levels:

1.  initial

2.  Repeatable (Disciplined).

3.  Defined (Consistent).

4.  Managed (Predictable).

5.  Optimizing (Continuous improvment).

Level 1:  Lowest Level, Basic process in place, little independence, little consistency, very ad-hoc.

Level 2:  Fully defined process, General consistency, informal review, weak configuration management, inconsistent 
training, ad-hoc testing.

Level 3:  Fully consistent, independence, complete review, training, repeatable baseline, Solid Configuration management.

Level 4:  Feedback process for continual process improvement, metrics

Level 5:  Multiple levels of review, complete & mature project management,

Example:  I have worked in level 1, 2, and 5 in the past.  Level 1 was not defect tracking, no configuration management, no requirement tracing or tracking.  Level 2 was some degree of discipline, some training, some configuration management (PVCS, VSS).  Level 3 - was full consistency and complete process, complete code review, complete configuration management (Clear Case), complete training?  Level 4 or 5 was continuous process improvement on D0178 review process had a system of check and balance for the review process as well.

# **_D0178B_**

Technically D0178B is a guide line for avionic software lifecycle.  In reality it is a restricted requirement.  D0178B is a software development and QA guide line for Avionics industry.  First version D0178 was a guideline covering the basic life cycle of an Avionic Software Development.  The second version D0178A added software component testing to obtain quality.  The current version D0178B enhanced the avionic software quality by adding planning, continuous monitoring, and testing for real-world conditions.

The three basic D0178B process are as follow: planning – development – correctness.

-  planning (Configuration management, Quality Assurance, Development, Testing).

-  Development (Requirement, design, implementation).

-  Correctness:  Testing / verification and Certification.

What are critical to D0178B attributes - integration testing, detailed planning, tractability, constancy, independent reviews?

DER is required to certify commercial RIUs.  It stands for Designated Engineering Representatives who is a liaison between manufacturer and FAA

What is D0178B and D0-254?  These are certification standards for airborne equipment.  D0178B for software & D0-254 for hardware.

What are the D0-178B Five Key Plans:

1.  PSAC:  Plan for the software aspect of certification.

2.  SQAP:  Software Quality Assurance Plan.

3.  SCMP:  Configuration Management for software.

4.  SWDP:  Software Development Plan.

5.  SWVP:  Software Verification Plan.

# **_Software Verification Plan_**

Address Reviews and acceptance, Describe traceability, Cover aspect of testing and integration,  include test environment and tools, discuss regression and re-verification

Functional Test (Black Box):

Normal Range Tests (White Box):

Robustness Tests (White Box):

Structural Coverage Test (White Box):

Criticality Level Pyramid:

   Level A:  Catastrophic

   Level B:  Hazardous/Severe

   Level C:  Major

   Level D:  Minor

   Level E:  No Effect.


***


Structural Code Coverage = SCC

MCDC Structural Code Coverage = MSCC

Criticality Level--SCC--MSCC--Cod Review--Configuration Management--Necessity of Low Level Requirement

Level A-----------Yes---Yes-----Yes-----------Tight----------------------Yes

Level B-----------Yes---No------Yes-----------Tight----------------------Yes

Level C-----------Yes---No------Yes-----------Medium---------------------Yes

Level D-----------No---No-------No------------Low------------------------No

Level E-----------N/A---N/A-----N/A-----------N/A------------------------N/A

# what is dead code
It is executable in binary format which does not trace to any functionality.  It is code which does not run in the normal mode of operation.

# what is deactivated code
It is executable in binary format which may not run in the normal mode of operation, however will run in special cases.  For example in the maintenance mode or future releases of the software.  The difference between dead code and deactivated code is the former code is removed from the application, however the latter is left in the application.

# What Structural Code Coverage
This is a formal software verification and validation covering the test cases showing all of the structural path are covered.  Must prove both path are executed.

if (clause 1)

    // do something.

else if (clause 2)

    // do something.

# MCDC (Multiple Condition Decision Coverage)
All the entry and exit conditions must be checked.  For example, there are 4 cases for the following logical clause

if (clause 1)

{

   //dosomething.

} else if( clasue 2)

{

   //dosomethingelse

}

# ARINC 429 Data Format

ARINC 429 is a data format for avionics.  It describes basic functionality for physical, mechanical, and electrical interfaces for digital information.  It is a two-wire data bus and the connection wires are twisted pairs.  Words are 32 bits in length and most data are a single data word.  ARINC 429 utilizes a unidirectional data bus standard (TX and RX on two separate ports) known as (DITS) Digital Information Transfer System.  Messages are transmitted at 100 Kbit/second to other elements.  The transmitter always transmits on either 32-bit data or NULL state.  Only 20 receivers can be connected to a single bus and one transmitter.

# ARINC 429 word format
Each ARINC 429 is a 32 bits value and contains the following fields:

1.   Bit 32 is a parity bit, it shows the word is not damaged during the process.

2.   Bit 30 to 31 is the sign status matrix (SSM).  It indicates the data in the word is valid.
     OP (Operation):  Indicates the data in the word is correct data.
     TEST:  Indicates the data in the word is provided by a test source.
     FAIL:  Indicates a hardware failure which causes the incorrect data.
     NCD  (No Computed Data):  Indicates the data is incorrect for a reason outside of hardware.  

3.   Bit 11 to 29 contains the data.  Some examples are BCD (Binary Code Decimal) and (BNR) two’s compliment.  

4.   Bits 9 and 10 are source/destination identifiers (SDI).  They indicate for which receiver the data is intended.

5.   Bits 1 to 8:  This is the label.

An example is as follow:

# Define bus DME_LEFT ARINC_429

Define packet  w001 bus DME_LEFT TX FREQ 10 is begin

Label 		1..8		reverse		init		8#001#;

SDI		9..10		discrete		init		0;

VALUE		19..29		BCD max	39.9 init	10.3 Range (8.0 , 36.9);

DME_Mode	11..13		discrete		init		1;

SSM		30..31		(VALID, NCD, FT, INVALID)	init	VALID;

end;

# An Example of Arinc 629

Define bus my_arinc_629 ARINC_629;

Define packet w001 bus my_arinc_629 TX FREQ 25 SIZE 15 is begin

LABEL	        0:0 .. 0:11     DISCRETE         INIT   16#001#;

CID             0:12 .. 0:15    DISCRETE         INIT   2#0101#;

WORDONE	        1:12 .. 1:15    BNR              INIT   0;

WORDTWO	        1:0 .. 1:11     DISCRETE         INIT   2#00000000#;

WORDTHREE       1:6 .. 1:6      VALID, INVALID)  INIT  VALID;

WORDFOUR        2:0 .. 2:15     BNR    MAX    4096   RANGE (-1000, 1000.0);

end;


# A 16 Bit Word
Modern computers have a natural word size of 16, 32, or 64 bits.  The key word "word" is the natural measure for data usage in any computer design.  A word is group of bits grouped together for machine processing.  The number of bits in a word is also referred to by word size or length.  In computer science a byte (pronounced "bite") is a unit measurement to store information.  It is usually consistent of 8 bits.

# Asynchronous communication

1.  In asynchronous communication transmits & receive clocks are independent.

2.  Simple interface (limited data rate usually < 64 Kbps (kilo bits per second).

3.  No clock sent (Tx & RX have their own clocks).

4.  Requires stop and start bits which increase overhead.

# Synchronous communication

1.  In synchronous communication transmit & Receive clocks are synchronized.

2.  The interface is more complex (high data rate of up to 10 Gbps.

3.  Clock sent with Data

The principle difference between the synchronous and asynchronous modes of transmission is that in the synchronous case, the receiver uses a clock which is synchronized to the transmitter clock. Synchronous transmission has the advantage that the timing information is accurately aligned to the received data, allowing operation at much higher data rates. It also has the advantage that the receiver tracks any clock drift which may arise (for instance due to temperature variation). The penalty is however a more complex interfaces design, and potentially a more difficult interface to configure



***
