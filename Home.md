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

	signal sinal_name : type_name;

We are going to describe 10 signal types only.

	BIT
	BIT_VECTOR
	STD_LOGIC
	STD_LOGIC_VECTOR
	STD_ULOGIC
	SIGNED
	UNSIGNED
	INTEGER
	ENUMERATION
	BOOLEAN


VHDL is Strongly data typed

Prohibited:

	entity eSimpleIO is
		 Port ( x: in  STD_LOGIC;
			   f: out  bit);
	end eSimpleIO;

	architecture Behavioral of eSimpleIO is
	begin
		f <= x;
	end Behavioral;


### Signal 
1. Represented as Data Object
2. Each data object has an associated Type

Example 
1. Bit: Values 0 and 1
2. STD_LOGIC: (Standard for logic values) Values: 0, 1, - (Don't care), Z (High Impedance)


### Library

    library IEEE;
    use IEEE.STD_LOGIC_1164.ALL;

Package: STD_LOGIC_1164
To be unpack: .ALL