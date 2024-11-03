# Code Token-Level Analysis and Aggregations

## Table 1: Token-Level Analysis and Regex Patterns

This table provides a token-level analysis for **Code Tokens**, **Tree-sitter**, and **Regex** labels.

<table>
  <tr>
    <th>Tool</th>
    <th>Token1</th>
    <th>Token2</th>
    <th>Token3</th>
    <th>Token4</th>
    <th>Token5</th>
    <th>Token6</th>
    <th>Token7</th>
    <th>Token8</th>
    <th>Token9</th>
    <th>Token10</th>
    <th>Token11</th>
    <th>Token12</th>
    <th>Token13</th>
  </tr>
  <tr>
    <td>Code Tokens</td>
    <td>def</td>
    <td>add_numbers</td>
    <td>(</td>
    <td>a</td>
    <td>,</td>
    <td>b</td>
    <td>)</td>
    <td>:</td>
    <td>return</td>
    <td>a</td>
    <td>+</td>
    <td>b</td>
    <td>(newline)</td>
  </tr>
  <tr>
    <td>Tree-sitter</td>
    <td>DEF</td>
    <td>IDENT</td>
    <td>LPAR</td>
    <td>IDENT</td>
    <td>COMMA</td>
    <td>IDENT</td>
    <td>RPAR</td>
    <td>COLON</td>
    <td>RETURN</td>
    <td>IDENT</td>
    <td>PLUS</td>
    <td>IDENT</td>
    <td>(newline)</td>
  </tr>
  <tr>
    <td>Regex</td>
    <td>N/A</td>
    <td>snake_case</td>
    <td>N/A</td>
    <td>single_letter</td>
    <td>N/A</td>
    <td>single_letter</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>single_letter</td>
    <td>N/A</td>
    <td>single_letter</td>
    <td>N/A</td>
  </tr>
</table>

## Table 2: Activation Aggregation and Corresponding BIO Labels

This section provides a representation of **Activation Aggregation** along with **BIO** labels for each token, divided into two different levels of aggregation.

### Table 2.1: Activation Aggregation 1 (Example Activation Values and Aggregation)

<table>
  <tr>
    <th>Tool</th>
    <th>Token1</th>
    <th>Token2</th>
    <th>Token3</th>
    <th>Token4</th>
    <th>Token5</th>
    <th>Token6</th>
    <th>Token7</th>
    <th>Token8</th>
    <th>Token9</th>
    <th>Token10</th>
    <th>Token11</th>
    <th>Token12</th>
    <th>Token13</th>
  </tr>
  <tr>
    <td>BIO</td>
    <td>B-Def</td>
    <td>I-Def</td>
    <td>O-Def</td>
    <td>B-Param</td>
    <td>O-Param</td>
    <td>B-Param</td>
    <td>O-Param</td>
    <td>O-Def</td>
    <td>B-Return</td>
    <td>B-Expr</td>
    <td>O-Expr</td>
    <td>B-Expr</td>
    <td>O</td>
  </tr>
  <tr>
    <td>Activation Values</td>
    <td>0.12</td>
    <td>-0.34</td>
    <td>0.56</td>
    <td>0.23</td>
    <td>-0.11</td>
    <td>0.45</td>
    <td>0.67</td>
    <td>0.89</td>
    <td>-0.22</td>
    <td>0.33</td>
    <td>-0.44</td>
    <td>0.55</td>
    <td>0.00</td>
  </tr>
  <tr>
    <td>Activation Aggregation 1</td>
    <td colspan="2" align="center">0.12, -0.34 (Avg: -0.11)</td>
    <td colspan="5" align="center">0.56, 0.23, -0.11, 0.45, 0.67 (Avg: 0.36)</td>
    <td align="center">0.89</td>
    <td align="center">-0.22</td>
    <td colspan="3" align="center">0.33, -0.44, 0.55 (Avg: 0.15)</td>
    <td>N/A</td>
  </tr>
</table>

## Table 3: Java BIO Labels

This section provides a representation of generated **BIO** labels for all unique layers, using the Tree-sitter library.

<table>
  <tr>
    <th>Tool</th>
    <th>Token1</th>
    <th>Token2</th>
    <th>Token3</th>
    <th>Token4</th>
    <th>Token5</th>
    <th>Token6</th>
    <th>Token7</th>
    <th>Token8</th>
    <th>Token9</th>
    <th>Token10</th>
    <th>Token11</th>
    <th>Token12</th>
    <th>Token13</th>
    <th>Token14</th>
    <th>Token15</th>
  </tr>
  <tr>
    <td>Code Tokens</td>
    <td>public</td>
    <td>int</td>
    <td>addNumbers</td>
    <td>(</td>
    <td>a</td>
    <td>,</td>
    <td>b</td>
    <td>)</td>
    <td>{</td>
    <td>return</td>
    <td>a</td>
    <td>+</td>
    <td>b</td>
    <td>;</td>
    <td>}</td>
  </tr>
  <tr>
    <td>REGEX</td>
    <td>camel_case</td>
    <td>camel_case</td>
    <td>camel_case</td>
    <td>O</td>
    <td>single_letter</td>
    <td>O</td>
    <td>single_letter</td>
    <td>O</td>
    <td>O</td>
    <td>camel_case</td>
    <td>single_letter</td>
    <td>O</td>
    <td>single_letter</td>
    <td>O</td>
    <td>O</td>
  </tr>
  <tr>
    <td>PROGRAM</td>
    <td>B-PROGRAM</td>
    <td>I-PROGRAM</td>
    <td>I-PROGRAM</td>
    <td>I-PROGRAM</td>
    <td>I-PROGRAM</td>
    <td>I-PROGRAM</td>
    <td>I-PROGRAMr</td>
    <td>I-PROGRAM</td>
    <td>I-PROGRAM</td>
    <td>I-PROGRAM</td>
    <td>I-PROGRAM</td>
    <td>I-PROGRAM</td>
    <td>I-PROGRAM</td>
    <td>I-PROGRAM</td>
    <td>O-PROGRAM</td>
   </tr>
  <tr>
    <td>METHOD_DECLARATION</td>
    <td>B-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>I-METHOD_DECLARATION</td>
    <td>O-METHOD_DECLARATION</td>
   </tr>
   <tr>
    <td>FORMAL_PARAMETERS</td>
    <td>O-KEYWORD</td>
    <td>O-KEYWORD</td>
    <td>O-IDENT</td>
    <td>B-FORMAL_PARAMETERS</td>
    <td>I-FORMAL_PARAMETERS</td>
    <td>I-FORMAL_PARAMETERS</td>
    <td>I-FORMAL_PARAMETERS</td>
    <td>O-FORMAL_PARAMETERS</td>
    <td>O-LBRACE</td>
    <td>O-KEYWORD</td>
    <td>O-IDENT</td>
    <td>O-PLUS</td>
    <td>O-IDENT</td>
    <td>O-SEMI</td>
    <td>O-RBRACE</td>
   </tr>
   <tr>
    <td>BLOCK</td>
    <td>O-KEYWORD</td>
    <td>O-KEYWORD</td>
    <td>O-IDENT</td>
    <td>O-LPAR</td>
    <td>O-TYPE_IDENTIFIER</td>
    <td>O-COMMA</td>
    <td>O-IDENT</td>
    <td>O-RPAR</td>
    <td>B-BLOCK</td>
    <td>I-BLOCK</td>
    <td>I-BLOCK</td>
    <td>I-BLOCK</td>
    <td>I-BLOCK</td>
    <td>I-BLOCK</td>
    <td>O-BLOCK</td>
   </tr>
   <tr>
    <td>LEAVES</td>
    <td>O-KEYWORD</td>
    <td>O-KEYWORD</td>
    <td>O-IDENT</td>
    <td>O-LPAR</td>
    <td>O-TYPE_IDENTIFIER</td>
    <td>O-COMMA</td>
    <td>O-IDENT</td>
    <td>O-RPAR</td>
    <td>O-LBRACE</td>
    <td>O-KEYWORD</td>
    <td>O-IDENT</td>
    <td>O-PLUS</td>
    <td>O-IDENT</td>
    <td>O-SEMI</td>
    <td>O-RBRACE</td>
   </tr>
</table>

## Summary

- **Table 1**: Provides a token-level breakdown with **Code Tokens**, **Tree-sitter** labels, and **Regex** patterns.
- **Table 2**: Displays **BIO** labels and **Activation Aggregation** at two levels:
  - **Table 2.1**: Aggregates based on general semantic roles (e.g., Function Definition, Function Parameters).
 
This approach splits the information for better clarity and understanding, highlighting both the token-level features and the higher-level aggregation analyses.
