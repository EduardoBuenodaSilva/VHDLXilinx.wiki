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

Signals declared in packages are like global variables used in computer programming languages, in contrast a signal declared in an architecture can be used only inside that architecture. Such signals are analogous to local variales in a programming language.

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

Each formal_name is the name of a port in the subcircuit. Each actual_name is the name of a signal in a code that instantiates the subcircuit. The order of the port and the signal that are related in the component does not need to be the same as the package declaration

### Concurrent assignment statements

Is used to assign a value to a signal in an architecure body. VHDL provides four types of concurrent statement:

1. Simple (Concurrent) Signal Assignment. 
2. Selected Signal Assignment (with ... select).
3. Conditional Assignment (when ... else).
4. Generate Statements (Structural generation).
5. Sequential assignment statements (inside process, procedure, function).

#### Simple assignment Statement

	y <= a and b;

1. Always active
2. Re-evaluated whenever a or b changes

Used for a logic or an arithmetic expression the general form is the following:

	signal_name <= expression;

Example:

	f <= (x1 and x2) or x3;

VHDL also support multibit logic expression, as in:

	signal A,B,C : std_logic_vector(1 to 3);
	C <= A and B;

This results in the following.

	C(1) <= A(1) and B(1)
	C(2) <= A(2) and B(2)
	C(3) <= A(3) and B(3)


1. Not executeed sequentially.
2. Continuous hardware connection.
3. All concurrent assignments run in parallel.

#### Assigning signals values using OTHERS

Assume that we want to set all bits in the signal S to 0. As we already know, one way to do is to write "s <="0000";", if the the number of bits in S is larger, a more convenient way of expressing the assignment is to use the word OTHERS, as in:

	S <= (OTHERS => '0');

This statement also sets all bits in S to '0' but has the advantage that it works for any number of bits.

The meaning is to set each bit of the destination operand to the value just assigned.

#### Selected Signal Assignment

	with sel select
		y <= a when "00",
				 b when "01",
				 c when "10",
				 d when others;

A selected signal assignment statement is used to set the value of a signal to one of several alternatives based on a selection criterion. The general form is 

	[label:] -- an optional label can be placed here
	with expression select
		signal_name <= expression when constant_value,
									 expression when constant_value;

Example 

	signal x1,x2,Sel,f : std_logic;
	.
	.
	.
	with sel select
		f <= x1 when '0',
				 x2 when others;

This code decribes a 2-to-1 multiplexer with sel as select input. In a selected signal assignment, all possible values of the select input, sel in this case, must be explicitly listed in the code. The word OTHERS provides an easy way to meet this requirement. It represents all possible values not already listed. 

Another requirement for selected signal assignment is that each when clause must specify a criterion that is mutually exclusive of the criteria in all other when clauses.

1. Very clear for Muxes
2. No priority brings safer logic
3. Best choice when selector is an encoded value

#### Conditional Signal Assignment

	y <= a when sel = '0' else
			 b when sel = '1' else
			 c;

Similar to the selected signal assignmen, the conditiona signal assignment is used to set a signal to one of several alternative values. The general for is 

	[label:] -- optional label can be placed here
	signal_name <= expression when logic_expression else
								 expression when logic_expression else
								 expression;

Example

	f <= '1' when x1 = x2 else '0';

One key difference in cmparition with the selected signal assignment has to be noted. The conditions listed after each WHEN clause need not to be mutually exclusive, because the conditions are given a priority from the first to the last listed.

Example

	library ieee;
	use ieee.std_logic_1164.all;

	entity priority is 
		port(req1, req2, req3: in  std_logic;
				 f 							 : out std_logic_vector(1 downto 0));
	end priority;

	architecture behaviour of priority is 
	begin 
		f <= '01' when req1 = '1' else
				 '10' when req2 = '1' else
				 '11' when req3 = '1' else
				 '00';
	end behaviour;

This code illustrates a priority encoder in which the highest priority request is indicated as the output of the circuit. In this circuit req1 has a highest priority than req2 and req3, and req2 has a highest priority than req3.

1. Priority logic
2. Enable logic
3. Order matters
4. Over use can hurt timing in large designs

### GENERATE statement

	gen_loop : for i in 0 to 7 generate
		y(i) <= a(i) and b(i);
	end generate;

1. Strucutral replication
2. Compile time Expantion
3. Code Generation
4. Cannot depend on signals


There are two variants for generate statement, the for generate and the if generate. It provides a convinient way of repeating either a logic expression or a component used in practice.

General form

	label 
	for index_variable in range generate
		statement1;
		statement2;
	end generate;

	label 
	if expression generate
		statement1;
		statement2;
	end generate;

One good example of the use of for generate was the code we made for the four bit adder that used the generate for instantiation of a component declared on a package.

### Defining an entity with Generics

It is possible to make a code more general by introducing another parameter that is called generic, it can represent the number of bits in a number of the adder circuit.

An example is given in the files that we programmed that uses the generics and the debouncer packages.

	entity fourbitadder is
	 generic(n: integer := 3);
	 port(CLK : in std_logic;
		  KEY1 : in  std_logic;
		  KEY2 : in  std_logic;
		  KEY3 : in  std_logic;
		  KEY4 : in  std_logic;
		  LED  : out  std_logic_vector(3 downto 0));
	
	end fourbitadder;

### Sequential assignment statements

1. Executed sequentially
2. Only valid inside process, procedure, function
3. Used for flip-flops, State machines and complex algorithms

The order in which the concurrent assignment statement in an archtecture body appears does not affect the meaning of the code. VHDL also provides another type of statements, called sequential assignment statements, for which the order of the statements in the code can affect the semantics of the code. There are 3 variants of the sequential assignment statements: IF statement, CASE statement and LOOP statement


#### PROCESS Statement

Since the order in which the sequential statements appears in VHDL code is significant, whereas the ordering of concurrent statements is not, the sequential statements must be separated from the concurrent statements this is accomplished using a process statement. The process statements appears inside an architecture body, and it encloses other statements within it. The IF, CASE, and LOOP statements can appear only inside a process. Variable data objects can be declared only inside process. The scope of the variable is limited to the process. The IF, CASE and LOOP statements can be used to describe either combinational or sequential circuits.

General form 

	[Process_label:]
	PROCESS [(signal name {, signal name})]
		[VARIABLE declaration]
	BEGIN
		[WAIT statement]
		[Simple Signal Assignment Statement]
		[IF Statements]
		[CASE Statements]
		[LOOP Statements]
	END PROCESS [Process_label];


##### IF Statement

General form

	if expression then
		statement;
	elif expression then
		statement;
	else
		statement;
	end if;

Example

	if sel = '0' then
		f <= x1;
	else
		f <= x2;
	end if;

##### Case Statement

General form

	case expression is
		when constant_value =>
			statment;
		when constant_value =>
			statment;
		when others =>
			statment;
	end case;

Example

	case sel is
		when '0' =>
			f <= x1;
		when others =>
			f <= x2;
	end case;

All possible valuations of the expression used for the when clauses must be listed; hence the others keyword is needed. Also all when clauses in the case statement must be mutually exclusive.						
