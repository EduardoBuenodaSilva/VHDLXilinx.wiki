# VHDL APPENDIX

## Based on Fundamentals of Digital Logic With VHDL Design Appendix A

VHDL is not case sensitive

### Comment

	--This a Valid Comment in VHDL

### Data Object

Information is represented in VHDL as data Objects
Types: signals, constants and variables

For circuits the most important is signals, they represent the logic signais in the circuit.

### Data Object Names

1. Any alphanumeric character may be used in the name as _
2. A name canbot be a keyword
3. A name it must begin with a letter
4. A name cannot end with _
5. A name cannot have two successives _

	Valid Names:
	1. x
	2. x_1
	3. xy

	Invalid Names:
	1. 1x_
	2. _x1_
	3. x__3


### Data Object Values and Number

Representation of a single eletrical signal: '1' or '0'
Representation of a multiple signal: "1020" - 4 bit signal, "10111001" - 8 bit signal

The value "1001" can represent a 4-bit signal and a the integer 9

Integers can be represented by the number without any quotes

### Signal Data Object

Represents eletrical signals

Areas of declaration:
	1. In an entity declaration
	2. Declarative section of Architecture
	3. Declarative section of a package

Must be declared with an associated type.

	--signal sinal_name : type_name;

We are going to describe 10 signal types only.

	--BIT
	--BIT_VECTOR
	--STD_LOGIC
	--STD_LOGIC_VECTOR
	--STD_ULOGIC
	--SIGNED
	--UNSIGNED
	--INTEGER
	--ENUMERATION
	--BOOLEAN

### BIT and BIT_VECTOR types

Are defined in VHDL Standard IEEE 1076 and 1164

No library is necessary

Values: '0' and '1'

An object of the type BIT_VECTOR is a linear array of BIT objects


	SIGNAL x1   : BIT;
	SIGNAL c    : BIT_VECTOR(1 to 4);
	SIGNAL Byte : BIT_VECTOR(7 downto 0);


In signal c the most-significant bit is referenced using the lowest index, and the least significant bit is referenced using the highest index.

	--c = b1 b2 b3 b4
	--1 - highest significant bit
	--4 - least significant bit

Referencing individual bits, syntax c(index):

	c <= "1010";

Results in:

	--c(1) = 1
	--c(2) = 0
	--c(3) = 1
	--c(4) = 0

This is useful to represent and array of bits.

In signal Byte the most-signficant bit is referenced using the highest index, and the least signficant bit is reference using the lowest index.

	--Byte = b7 b6 b5 b4 b3 b2 b1 b0
	--7 - most significant bit
	--0 - least signficat bit

Is useful if the signal represents a binary number

Referencing individual bits, syntax c(index):

	Byte <= "10011000";

Results in:

	--Byte(7) = 1
	--Byte(6) = 0
	--Byte(5) = 0
	--Byte(4) = 1
	--Byte(3) = 1
	--Byte(2) = 0
	--Byte(1) = 0
	--Byte(0) = 0



### STD_LOGIC and STD_LOGIC_VECTOR types

Are defined in VHDL Standard IEEE 1164

Library is necessary, we must include the following

	LIBRARY ieee;
	USE  iee.std_logic_1164.all;

Provides access to the std_logic_1164 package 

Values: 

	'0' -- Strong Low Signal
	'1' -- Strong High Signal
	'Z' -- High Impedance
	'-' -- Don't Care
	'L' -- Weak Low Signal
	'H' -- Weak High Signal 
	'U' -- Unitialized
	'X' -- Unknown
	'W' -- Unknown Signal

1. 'Z': High Impedance. Represents a floating signal, as produced by a tri-state buffer when its output is disabled (disconnected).

2. '-': Don't Care. Used to explicitly state that the logic value of a signal does not matter in a given context (e.g., within a case statement or a truth table), which can assist synthesis tools in optimizing the design. 

3. 'L': Represents a weak logic low signal. If a strong '1' and a weak 'L' are driven onto the same signal, the strong '1' prevails.

4. 'H': Represents a weak logic high signal. If a strong '0' and a weak 'H' are driven onto the same signal, the strong '0' prevails.

5. 'U': Uninitialized. The default value for all signals at the start of a simulation, indicating that a signal has not yet been assigned a value.

6. 'X': Unknown (forcing). Indicates an unresolvable conflict, typically when multiple strong drivers attempt to assign different values (e.g., '0' and '1') to the same signal.

7. 'W': Represents a weak unknown signal. The value is weak, and it's impossible to determine if it should be '0' or '1'. 

An object of the type STD_LOGIC_VECTOR is an Array of STD_LOGIC values

Example

	SIGNAL 	x1, x2, cin, cout, sel 	: STD_LOGIC;
	SIGNAL 	C 						: STD_LOGIC_VECTOR(1 TO 4);
	SIGNAL 	X, Y, S 				: STD_LOGIC_VECTOR(3 DOWNTO 0);

STD_LOGIC_VECTORS signals can be used as binary numbers in arithmetic circuit by including in the code the statement

	USE ieee.std_logic_signed.all; 		-- Compiler generates a circuit for signed numbers
	USE ieee.std_logic_unsigned.all;	-- Compiler generates a circuit for unsigned numbers

This package specifies that is legal to use the  STD_LOGIC_VECTOR signals with arithmetic operators like '+'


### STD_ULOGIC type

The STD_LOGIC is a subtype of STD_ULOGIC

Values: The same as STD_LOGIC

The only difference is has to with the concept of Resolution Function. 

Resolution function is used to determine what value a signal should take if there are two sources for that signal

<img width="274" height="310" alt="Capture" src="https://github.com/user-attachments/assets/b2e5a8de-e7be-4ea7-a065-de6016ad29a9" />

In this case if both trigger for the two tri-state function were high, then in VHDL a resolution function would come into action to solve what value the output would receive.

The type STD_LOGIC allows multiple sources for a signal, it resolve the correct value using a function that is provided with the STD_LOGIC_1164 package, the STD_ULOGIC does not permit a signal to have multiple sources.

### SIGNED and UNSIGNED types

Library: IEEE.std_logic_signed.all

Library: IEEE.std_logic_unsigned.all

The two packages std_logic_signed and std_logic_unsigned adds arimethic operation to the type std_logic_vector, and interpret it implicitly as signed (std_logic_signed) or usigned (std_logic_unsined)

	Example:
	Library IEEE;
	USE ieee.std_logic_signed.all  ;

	signed a, b: std_logic_vector(7 downto 0);  
	signed c: std_logic_vector(7 downto 0);  

	c <= a+b; -- It will only work because we imported the packages above


#### The SIGNED and UNSIGNED are types

Library: numeric_std.all

They come with the standard IEEE, besides std_logic_signed and std_logic_unsigned come under IEEE they were produced by Synopsys, being not standard, while SIGNED and UNSIGNED are standard from IEEE, what they do is to give arithmetic to std_logic_vector

SIGNED is two's complement numbers

UNSIGNED is unsigned numbers


	Modern Way
	
	library IEEE;
	use IEEE.std_logic_1164.all;
	use IEEE.numeric_atd.all;
	
	signal a,b : unsigned(7 downto 0);
	signal c   : unsigned(7 downto 0);
	
	c <= a + b;


