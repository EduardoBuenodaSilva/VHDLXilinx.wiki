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
	end package_name

The current area of package creation can be referenced by the word work, this means that the syntesizer will search in the current directory to find the package just declared.

	LIBRARY work; 						-- the current project library
	USE work.user_package_name.all;

The compilation order matters for example:

	1) adder_pkg.vhd
	2) full_adder.vhd
	3) adder16.vhd

Signals declared in packages are like global variables used in computer programming languages, in contrast a signal declared in an architecture can be used only insed that architecture. Such signals are analogous to local variales in a programming language.

### Using a subcircuit

A VHDL entity defined in one source code file can be used as subcircuit in another source code file. In VHDL jargon, the subcircuit is called a component. A subcircuit must be declared usign a component declaration.

This statement specifies the name of the subcircuit and gives the names of its inputs and outputs ports. The component declaration can appear either in the declaration region of an architecture or in a package declaration. The general form is:

	COMPONENT component_name
		[GENERIC (parameter_name : integer := default_value
				  parameter_name : integer := default_value);]
		PORT([SIGNAL] signal_name {, signal_name} : [mode] type_name;
			 [SIGNAL] signal_name {, signal_name} : [mode] type_name);
	END COMPONENT;

Once the component declarion is given, the component can be instantiated as subcircuit. This is done using a component instatiation statement. It has the general form 

	instance_name : component_name PORT_MAP(
		formal_name => actual_name {, formal_name => actual_name});

