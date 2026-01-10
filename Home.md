# VHDL APPENDIX

## Based on Fundamentals of Digital Logic With VHDL Design Appendix A

VHDL is not case sensitive

## Data Objects, Signals, Variables and Operators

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

### INTEGER Type

An INTEGER signal represents a binary number. The code does not give the numbers of bits in the signal, as it does with std_logic_vector signals. By default an INTEGER has 32-bits and can represent numbers from 2,147,483,647 to -2,147,483,647

### BOOLEAN Type

An BOOLEAN Type can have the values TRUE or FALSE where TRUE is equivalent to 1 and FALSE is equivalent to 0

	SIGNAL Flag : Boolean;

### ENUMERATION Type

Is one for which the possible values that the signal can have are user specified. The general form of an ENUMERATION is:

	TYPE enumerated_type_name IS (name {, name});

The most common use of a enumeration type is for specifying the state of a finite-state machine.

	TYPE State_type IS (stateA, stateB, stateC);
	SIGNAL y : State_type;

This declares a signal named y, for which the legal values are stateA, stateB, stateC

### CONSTANT Data Objects

A CONSTANT is a data object whose value cannot be changed. Unlike a Signal a CONSTANT does not represent a wire in a circuit. The general form  of a CONSTANT declaration is

	CONSTANT constant_name : type_name := constant value;

The purpose of a constant is to improve the readability of the code, by using the name of the constant instead of a value or number.

Example

	CONSATNT constant_name : std_logic_vector(3 downto 0) := "0000";

### VARIABLE Data object

1. VARIABLE are used sometimes to hold the result of a computation and for the index in loops.

### Type conversion

Necessary to do inside a process, we need to include numeric_std for modern conversions

	library ieee;
	use ieee.std_logic_1164.all;
	use ieee.numeric_std.all;

	entity integer_to_slv is
	  port (
	    clk : in  std_logic;
	    y   : in  integer range 0 to 255;
	    x   : out std_logic_vector(7 downto 0)
	  );
	end entity integer_to_slv;

	architecture rtl of integer_to_slv is
	begin

	  process(clk)
	  begin
	    if rising_edge(clk) then
	      x <= std_logic_vector(to_unsigned(y, 8));
	    end if;
	  end process;

	end architecture rtl;

### Arrays

BIT_VECTOR and STD_LOGIC_VECTOR types are arrays of the BIT and STD_LOGIC signals, respectively. The definition of these arrays which are provided as part of the VHDL standards are:

	TYPE BIT_VECTOR IS ARRAY(NATURAL RANGE <>) OF BIT;
	TYPE STD_LOGIC_VECTOR IS ARRAY(NATURAL RANGE <>) OF STD_LOGIC;

The syntax (NATURAL RANGE <>) has the effect of allowing the user to set the size of the array when a data object of either type is declared. Arrays of any type can be defined by the user. For example:

	TYPE Byte is ARRAY(7 downto 0) of std_logic;
	SIGNAL x: Byte;

Example that defines a two-dimensional array

	TYPE RegArray IS ARRAY(3 downto 0) OF STD_LOGIC_VECTOR(7 downto 0));
	SIGNAL R : RegArray;

The syntax R(i), where 3 >= i >= 0 is used to refer t element i of the array. The syntax R(i)(j), where 7 >= j >= 0, is used to refer to one bit in the array R(i). This bit has the type STD_LOGIC. 

### Operator 

Operator in the same class have the same precedence, in a logic expression the opeators are evaluated from left to right. Parentheses should always be used to ensure the correct  interpretation of the expression.

| Precedence | Operator Class | Operators |
|------------|----------------|-----------|
| Highest    | Miscellaneous  | `**`, `ABS`, `NOT` |
|            | Multiplying    | `*`, `/`, `MOD`, `REM` |
|            | Sign           | `+`, `-` |
|            | Adding         | `+`, `-`, `&` |
|            | Relational     | `=`, `/=`, `<`, `<=`, `>`, `>=` |
| Lowest     | Logical        | `AND`, `OR`, `NAND`, `NOR`, `XOR`, `XNOR` |

## Design

### VHDL Design Entity 

A circuit or a subcircuit described in VHDL is called a design entity, or just entity, the entity has two main parts

	1. Entity: Specifies the inputs and outputs.
	2. Archtecture: Which give the circuits details.

<table>
  <thead>
    <tr>
      <th>Entity</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <!-- Inner Table starts here -->
        <table>
          <thead>
            <tr>
              <th>Declarations</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Entity</td>
            </tr>
            <tr>
              <td>Architecture</td>
            </tr>
          </tbody>
        </table>
        <!-- Inner Table ends here -->
      </td>
    </tr>
    <tr>
    </tr>
  </tbody>
</table>

#### Entity Declaration 

The inputs and outputs in an entity are specified using the ENTITY Declaration, the name of the entity can be any legal VHDL name, the "[]", indicates a optional item. 

	ENTITY 	entity_name IS 
		PORT([SIGNAL] signal_name{, signal_name} : [mode] type_name;
			 [SIGNAL] signal_name{, signal_name} : [mode] type_name;)
	END entity_name;

The inputs and outputs are specified using the keyword PORT, whether each port is a INPUT, OUTPUT or a bidirectional signal it is specified in the mode of the port, if the mode is not specified by default it is an input.

<table>
  <thead>
    <tr>
      <th>Mode</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>IN</td>
      <td>SIGNAL that is an INPUT</td>
    </tr>
    <tr>
      <td>OUT</td>
      <td>SIGNAL that is an OUTPUT. The value of the signal can not be used inside the entity. Which means that in an assignment statement, the signal can appear only to the left of the <= operator.</td>
    </tr>
    <tr>
      <td>INOUT</td>
      <td>SIGNAL that is both an INPUT and an OUTPUT. This mode of signal can be read and write.</td>
    </tr>    
    <tr>
   	  <td>BUFFER</td>
      <td>SIGNAL that is an OUTPUT. The value of the signal can be used inside the entity. Which means that in an assignment statement, the signal can appear in both sides of the <= operator.</td>
    </tr>
  </tbody>
</table>


### Architecture Declaration

An Architecture provides the ciruit details for an ENTITY. It has two main parts the declarative region and the body. The declarative region comes before the BEGIN keyword. It can be used to declare signals, user defined types, and constants. It can also be used to declare components and to specify attributes.

The functionality of an enity is specified in the architecture body, which follows the BEGIN keyword. This specification involves statements that defines the logic functions in the circuit, which can be given in a variaty of ways.

### Example of a fulladder circuit

The following code represents a fulladder circuit, the entity specifies the input and output signals, the architecture defines teh functionality of the circuit using two logical equations.

	Mapping:

	#USER LEDs
	NET "LED<0>" LOC = "P4" | IOSTANDARD = LVCMOS33;
	NET "LED<1>" LOC = "N5" | IOSTANDARD = LVCMOS33;

	#USER PUSHBUTTONS

	NET "KEY1" LOC = "C3" | IOSTANDARD = LVCMOS33;
	NET "KEY2" LOC = "D3" | IOSTANDARD = LVCMOS33;
	NET "KEY3" LOC = "E4" | IOSTANDARD = LVCMOS33;
	
	VHDL 

	library IEEE;
	use IEEE.STD_LOGIC_1164.ALL;

	entity fulladder is
		port( KEY1, KEY2, KEY3 : IN STD_LOGIC;
			   LED : OUT STD_LOGIC_VECTOR(1 downto 0));
	end fulladder;

	architecture Behavioral of fulladder is
		signal cin, x, y: std_logic;
		signal s, cout: std_logic;
		
		--cin Carry in
		--x first bit
		--y second bit
		
		--s sum bit
		--cout carry out
	begin
		cin <= not KEY1;
		x <= not KEY2;
		Y <= not KEY3;
		
		s <= (x xor y xor cin);
		cout <= (x and y) or (x and cin) or (y and cin);
		
		LED(0) <= s;
		LED(1) <= cout;

	end Behavioral;

### Package

A VHDL package serves as a repository. It is used to hold VHDL code that is of general use. The package can be included for use in any number of other source code file, which can then use the definition provided in the package. Like an architecture a package can be divided in two main parts package declaration and package body, the package body is an optional part.

The general form of a package declaration is show bellow, definitions provided by the package, such as the definition of a type, can be used in any source code file that includes the statement.

	LIBRARY library_name;
	USE library_name.package_name.all;

The library_name represents the location in the computer file system where the package is stored. A library can be build by the OEM of the FPGA or can be created by the user that is called user library.

An example of a library that had been discussed is the library provided by IEEE, we used the following packages, std_logic_1164, std_logic_signed and std_logic_unsigned. The general form of a library is presented:

	PACKAGE package_name IS
		[TYPE declarations]
		[SIGNAL delcarations]
		[COMPONENT declarations]
	end package_name;
