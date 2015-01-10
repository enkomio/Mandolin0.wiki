### Introduction
Oracle are XML files used to verify if a given request has successful identified a password or not. You can specify to use a given Oracle through the `--oracle` option.

This is an example of Oracle:

```
<Oracle>
	<NegativeMatch>
		<Text>Incorrect username or password</Text>
		<Text>403</Text>
		<Text>417 Expectation Failed</Text>	
		<Text>loginform</Text>
	</NegativeMatch>
	<PositiveMatch>
		<Text>Log Out</Text>
		<Text>Log out</Text>
		<Text>302 Moved Temporarily</Text>
	</PositiveMatch>
</Oracle>
```

The specified `Text` are in **OR** condition, instead the `NegativeMatch` and `PositiveMatch` are in **AND** condition. Considering the previous example a password is found if one of the `Text` of the `PositiveMatch` is found and none of the `Text` of the `NegativeMatch` is found.

### Creating a new Oracle
If you are auditing a custom web application or simply there is any oracle for a given Web App, you need to create a new oracle. In order to do so you need:

* Create a new Directory in the `Data\Oracles` directory with the name of the oracle that you want to create (eg. MyOracle)
* Create in the newly created directory a file with the same name and with `.xml` extension (eg. MyOracle.txt)
* Fill this file with the proper XML content according to the specification given in the Introduction paragraph.