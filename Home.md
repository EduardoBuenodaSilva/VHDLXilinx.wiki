# VHDL

## Basic Informations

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