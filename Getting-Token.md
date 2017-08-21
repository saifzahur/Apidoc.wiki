## API End Point
{Base URL}/oauth/v1/token

## HTTP methood
POST

## Header Content
<table>
<tr>
   <td>Key</td>
   <td>value</td>
</tr>
<tr>
   <td>Accept</td>
   <td>application/json</td>
</tr>
<tr>
   <td>Content-Type</td>
   <td>application/x-www-form-urlencoded</td>
</tr>
</table>

## Body Content
Encoding type: x-www-form-urlencoded

<table>
<tr>
   <td>Key</td>
   <td>Description</td>
</tr>
<tr>
   <td>client_id</td>
   <td>client id provided by us</td>
</tr>
<tr>
   <td>client_secret</td>
   <td>aclient secret provided by us </td>
</tr>
<tr>
   <td>grant_type</td>
   <td>value should be _client_credentials_</td>
</tr>


</table>
