## Overview ##

We need to be able to define rules based on values.

A rule must evaluate to a level, a boolean, or a value.

## Values ##

Values are:

* string values such as the value of a specific tag.
* numeric values such as the value 'lanes' or 'maxspeed'
* date values.
	
There is nothing to stop someone from entering a string for a field that should contain a number.

There should be the possibility of default values.

String values may be constant

String values may be environmental (Current date/time).

The number of tags.

## Rules ##

Rules evaluate to True or False. They are based on:
Does a tag key exist (e.g. Is there a highway tag?)
Does a tag key/subkey exist? 
Does a tag key/value exist?
Does a tag key/numeric value have a value <, <=, ==, !=, >, >= a numeric value.

## Rule Operations ##

And
Or
Not 

## Other ##

Should this rule-set be independent of the intersection approach?

We may want to output other JSON data

 * The number of levels
 * The min/max of the lat/long.