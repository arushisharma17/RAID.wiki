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
    <td>Activation Aggregation 1</td>
    <td colspan="2" align="center">______Function Definition______</td>
    <td colspan="5" align="center">______Function Parameters______</td>
    <td align="center">Colon</td>
    <td align="center">Return Statement</td>
    <td colspan="3" align="center">______Expression______</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Activation Aggregation 2</td>
    <td colspan="1" align="center">______Keyword______</td>
    <td colspan="1" align="center">______Function Name______</td>
    <td colspan="5" align="center">______Parameters List______</td>
    <td align="center">Delimiter</td>
    <td align="center">Control Flow</td>
    <td colspan="3" align="center">______Operands & Operator______</td>
    <td>N/A</td>
  </tr>
</table>
