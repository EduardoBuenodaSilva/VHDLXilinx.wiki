# VHDL

## Basic Informations

Signal is represented as data object
has an associated type,




`----------------------------------------------------------------------------------
-- Company: 
-- Engineer: 
-- 
-- Create Date:    23:52:48 12/06/2025 
-- Design Name: 
-- Module Name:    Example1 - Behavioral 
-- Project Name: 
-- Target Devices: 
-- Tool versions: 
-- Description: 
--
-- Dependencies: 
--
-- Revision: 
-- Revision 0.01 - File Created
-- Additional Comments: 
--
----------------------------------------------------------------------------------
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

-- Uncomment the following library declaration if using
-- arithmetic functions with Signed or Unsigned values
--use IEEE.NUMERIC_STD.ALL;

-- Uncomment the following library declaration if instantiating
-- any Xilinx primitives in this code.
--library UNISIM;
--use UNISIM.VComponents.all;

entity eSimpleIO is
    Port ( Signal1 : in  STD_LOGIC;
           Signal2 : in  STD_LOGIC;
           Signal3 : in  STD_LOGIC;
           Funct : out  STD_LOGIC);
end eSimpleIO;

architecture Behavioral of eSimpleIO is

	signal x1 : std_logic;
	signal x2 : std_logic;
	signal x3 : std_logic;`