<div>

<table>
<tr>
<td>Test Type</td>
<td>Scope/Cadence</td>
<td>Testing tool</td>
</tr>
<tr>
<td>Unit testing</td>
<td>

<span dir="">Scope </span>- Covers the functionality of the app <span dir="">Cadence </span>- Every time pipeline runs
</td>
<td>

PyTest for Flask

Jest for Cypress
</td>
</tr>
<tr>
<td>Layout testing</td>
<td>Scope - Tests that the UI components are as intended in terms of position, colour, typography and style Cadence - Every time the pipeline runs</td>
<td>Cypress</td>
</tr>
<tr>
<td>Accessibility Testing</td>
<td>Scope - Tests that the UI components meet the WCAG2.1AA standards Cadence - Performed manually on every new page</td>
<td>Evinced Wave</td>
</tr>
<tr>
<td>Compatibility</td>
<td>

Scope - Covers the basic user journey as described below for the following :

Desktop - Chrome iPhone - Safari iPhone - Chrome Samsung - Chrome

Cadence - Performed manually on every new page
</td>
<td>N/A - Manual</td>
</tr>
<tr>
<td>System Testing</td>
<td>

Scope - Covers the full user journey through the UI 

Cadence - After pipeline deploys to the UI or server
</td>
<td>Cypress</td>
</tr>
</table>

</div>