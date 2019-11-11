# Intro

Supporting methods provide additional information for domain-object actions or properties:

[source,java]
----
@Action
Object anAction(X, Y, Z)
                ^
                :
+---------------+
:
+
X default0AnAction(); // provides a default for parameter index=0 (X)
----

# Existing supporting methods (version 1.16.x)
NOTE: Those returning *String* also have a variant returning *TranslatableString*.  
Those returning *Collection<T>* also support *T[]*.  

For simplicity we only list those for actions. (There are variants for domain-object properties as well, but these are all no-arg supporting methods.)

## No-arg supporting methods
https://isis.apache.org/guides/rgcms/rgcms.html#_rgcms_methods_prefixes_disable[disable]
[source,java]
----
@Action
Object anAction(X, Y, Z)

String disableAnAction(); // decides 'edit-ability', returns reason (if any)
----

https://isis.apache.org/guides/rgcms/rgcms.html#_rgcms_methods_prefixes_hide[hide]
[source,java]
----
@Action
Object anAction(X, Y, Z)

boolean hideAnAction(); // decides rendering visibility
----

https://isis.apache.org/guides/rgcms/rgcms.html#_rgcms_methods_prefixes_choices[choices]
[source,java]
----
@Action
Object anAction(X, Y, Z)
                ^
                :
     +----------+
     :  Choices
     +
Collection<X> choices0AnAction(); // provides choices for parameter index=0 (X)
----

https://isis.apache.org/guides/rgcms/rgcms.html#_rgcms_methods_prefixes_default[default]
[source,java]
----
@Action
Object anAction(X, Y, Z)
                ^
                :
+---------------+
:
+
X default0AnAction(); // provides a default for parameter index=0 (X)
----

## Single-arg supporting methods

https://isis.apache.org/guides/rgcms/rgcms.html#_rgcms_methods_prefixes_validate[validate]
[source,java]
----
@Action
Object anAction(X, Y, Z)
                +
                :
                +--------+
                         :
                         +
String validate0AnAction(X); // returns validation-failure (if any) for parameter index=0 (X)
----

https://isis.apache.org/guides/rgcms/rgcms.html#_rgcms_methods_prefixes_autoComplete[autoComplete]
[source,java]
----
@Action
Object anAction(X, Y, Z)
                ^
                :
     +----------+
     :  Choices
     +
Collection<X> autoComplete0AnAction(String search); // provides 'narrowed' choices for parameter index=0 (X)
----

## Multi-arg supporting methods

https://isis.apache.org/guides/rgcms/rgcms.html#_rgcms_methods_prefixes_choices[choices] (dependent)
[source,java]
----
@Action
Object anAction(X, Y, Z)
                ^  +  +
                :  :  : 
     +----------+  +--+--------+--+
     :  Choices                :  : 
     +                         +  + 
Collection<X> choices0AnAction(Y, Z); // provides dependent choices for parameter index=0 (X)
----

https://isis.apache.org/guides/rgcms/rgcms.html#_rgcms_methods_prefixes_validate[validate] (all args)
[source,java]
----
@Action
Object anAction(X, Y, Z)
                +  +  +
                :  :  :
                +--+--+-+--+--+
                        :  :  :
                        +  +  +
String validateAnAction(X, Y, Z); // returns validation-failure (if any)
----
