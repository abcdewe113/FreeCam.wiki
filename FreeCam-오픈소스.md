Welcome to the FreeCam wiki!
<h2>현재 어셈블리버전 불러오는 방법 </h2>
<p>private void Button3_Click(object sender, EventArgs e)<br>       
 {<br>
GetProductVersion();<br>
 }<br>
<br>
private void GetProductVersion()<br>
 {<br>
 label5.Text = Application.ProductVersion;<br>
 }</p>