This project is a part of the Open-Source Project Custom-MADE (see [here](https://github.com/schubmat/Custom-MADE)).

It is the implementation of a Bachelor thesis (see [References](./References.md)) at _BTU Cottbus-Senftenberg_.

## Target of the Project
The idea of this project was to **add graphical support to textual domain specific languages** (DSLs).
To fulfill this task one needs a language server for the DSL which supports not only text, 
but also graphics. This can be a cumbersome task, but using this method, it can be defined on
a very abstract level.

## Workflow
The workflow builds around documenting decisions. To do this, DSLs are derived, which fit the 
purpose of the user. To be more specific, there is a metamodel, from which DSLs are derived. 
This concept it shown below.

![Model Level](./Model-Levels_3.svg)

M2: Metamodel level <br />
M1: "DSL" level (so a  specific language) <br />
M0: The document which is created by using a language. <br />

The DSLs are not derived in this project! This is addressed in the original [Custom-MADE language server repository](https://github.com/schubmat/Custom-MADE-DSLs).
This repository only shows the resulting language server of a DSL. <br />
The DSL within this project is only an example language which could be derived from the metamodel.