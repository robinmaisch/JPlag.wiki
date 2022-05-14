As of Version 3.0.0, JPlag supports 7 types of input, including Java, C++, C#, Python, and natural language style text. If your favorite programming language is still missing, learn here how to create a frontend for it.



### What you need ###

1. an implementation of the relevant interfaces Language and Token
2. a Parser for your programming language
3. an Adapter to adapt the proprietary Tokens of the Parser to jPlag Tokens
4. an abstraction strategy to decide which set of tokens is relevant to the structure of the file



### General Structure ###

Frontends in JPlag are separate submodules of JPlag, which must be reflected in the `pom.xml` of each frontend.

```
    <parent>
        <groupId>de.jplag</groupId>
        <artifactId>aggregator</artifactId>
        <version>${revision}</version>
    </parent>
```
Furthermore, all frontends rely on the interfaces supplied by the `frontend-utils` submodule of JPlag.

```
   <dependencies>
        <dependency>
            <groupId>de.jplag</groupId>
            <artifactId>frontend-utils</artifactId>
        </dependency>
        <dependency>
            <groupId>de.jplag</groupId>
            <artifactId>frontend-testutils</artifactId>
            <version>${revision}</version>
            <type>test-jar</type>
            <scope>test</scope>
        </dependency>
    </dependencies>
```
For all Java classes needed (for a supposed programming language 'MyLang'), we suggest they be created in the package `de.jplag.mylang`.



### 1. Language and Token ###

The **Language interface** represents programming languages that JPlag can work with. It encorporates a set of properties specific to the language, such as the standard file extensions, and a set of configurations that modify the behavior of JPlag when processing submissions.

```mermaid
classDiagram
class Language {
<<interface>>
+parse(File, String[]) TokenList
+minimumTokenMatch() int
+getName() String
+suffixes() String[]
}
```

The abstract class **Token** represents a syntactic[^1] unit of code that appears in a submission, e.g. an assignment, a variable definition, or the beginning or end of a method. A `Token` object stores its position in the source code, and most crucially, its type (an integer). Depending on the `Language`, the specification of what counts as a Token varies greatly, therefore, you need to supply:
 - a custom map of types of `Token`s to their corresponding number (`class` = 2, `import` = 3, ...),
 - a concrete `Token` class.

An easy way to realise the map is to have the `Token` class implement a special `TokenConstants` interface that contains an integer constant for each type of `Token`. This way, the constants are easily accessible in your `Token` class while keeping their definitions separate.

```mermaid
classDiagram
class MyTokenConstants {
<<interface>>
T_CLASS_DEFINITION_START
T_ASSIGNMENT
T_IF_END
...
}
MyTokenConstants <|.. MyToken
Token <|.. MyToken
class Token {
<<interface>>
-int line
-int column
-int length
-int type
+type2string() String
}
class TokenList {
    -List~Token~ tokens
    +addToken(int) void
}

TokenList --> Token
```

As may be noticable from the example `Token` types above, the token types need to account for the nested structure of the code themselves, because the `TokenList` data structure cannot save any kind of depth information that a tree could. Structural elements like the bodies of classes, methods and control flow statements must be represented as a `BEGIN` token and an `END` token. For "leaf" elements of which you do not want to save the inner structure (e.g. nested expressions), a single token suffices.

[^1]: Read syntactic as opposed to lexical units. As JPlag generally operates on a rather coarse-grained structural abstraction of the code, lexical tokens like operators or even variable names should be omitted from the `TokenList`.



### 2. Parser ###

To generate a `TokenList` from submissions, the source code needs to be (lexed and) parsed. Parser implementations in Java for virtually any programming language are available online. We present two approaches that are already used in JPlag frontends for parsing.
Both parsers produce a representation of the Abstract Syntax Tree (AST) of the source code, using their own implementation of `Token`s.


#### A Hard-coded Parser: the JavaCompiler API ####

A [Java Compiler API](https://docs.oracle.com/en/java/javase/17/docs/api/java.compiler/module-summary.html) is included in the standard Java API.
A JavaCompiler object can be obtained using `ToolProvider.getSystemJavaCompiler()`. 

[...]

#### A Parser Generator: ANTLR 4 ####

[ANTLR - ANother Tool for Language Recognition](https://www.antlr.org/) is a library that generates parsers from grammar definitions (`.g4` files). The generated parsers, in turn, are Java classes that can be used in JPlag frontends to parse submissions on runtime. 

```mermaid
flowchart BT
    Grammar["Grammar.g4"]
    MyParser.java --generated-from--> Grammar
    MyLexer.java --generated-from--> Grammar
    MyBaseListener.java --generated-from--> Grammar
```

The ANTLR Maven Plugin needs to be included into your frontend POM file as a dependency.

´´´
    <dependency>
        <groupId>org.antlr</groupId>
        <artifactId>antlr4-runtime</artifactId>
    </dependency>
```
To generate all needed classes from the ANTLR `.g4` files, include the antlr4 goal in the build goal:
```
    <build>
        <plugins>
            <plugin>
                <groupId>org.antlr</groupId>
                <artifactId>antlr4-maven-plugin</artifactId>
                <executions>
                    <execution>
                        <goals>
                            <goal>antlr4</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
```
[...]

### Make Your Language Available To JPlag ###

For JPlag to recognize your language as an option, add it to `LanguageOption`, providing its name and the class path of the corresponding `Language` class.
```
public enum LanguageOption {
    JAVA("java", "de.jplag.java.Language"),
    PYTHON_3("python3", "de.jplag.python3.Language"),
    // ...
    MYLANGUAGE("mylang", "de.jplag.mylang.Language");

   // ...
}
```
It will be added to the various help output of the CLI automatically.

