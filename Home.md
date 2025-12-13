# VHDL

## Basic Informations

Signal is represented as data object
has an associated type,



   `library IEEE;
    use IEEE.STD_LOGIC_1164.ALL;

    entity eSimpleIO is
    Port ( Signal1 : in  STD_LOGIC;
           Signal2 : in  STD_LOGIC;
           Signal3 : in  STD_LOGIC;
           Funct : out  STD_LOGIC);
    end eSimpleIO;

    architecture Behavioral of eSimpleIO is

	signal x1 : std_logic;
	signal x2 : std_logic;
	signal x3 : std_logic;

    begin

	x1 <= not Signal1;
	x2 <= not Signal2;
	x3 <= not Signal3;
	
	Funct <= (x1 and x2) or (not x2 and x3);

    end Behavioral;`



