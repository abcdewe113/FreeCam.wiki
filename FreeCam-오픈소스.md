FreeCam Open Source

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
<h2>시작 프로그램 추가 제거</h2>
        <P>private void CheckBox1_CheckedChanged(object sender, EventArgs e)<br>
        {<br>
            #region<br>
            RegistryKey rkey = Registry.CurrentUser.OpenSubKey<br>
            ("SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Run", true);<br>
<br>
            if (CK1.Checked)<br>
                rkey.SetValue("ProgramName", Application.ExecutablePath.ToString());<br>
            else<br>
                rkey.DeleteValue("ProgramName", false);<br>
            #endregion<br>
        }<br>
<br>
        private void VheckBox6_CheckedChanged(object sender, EventArgs e)<br>
        {<br>
            if (CK6.Checked)<br>
            {<br>
                MessageBox.Show("준비중입니다.", "준비중");<br>
            }<br>
            else<br>
            {<br>
<br>
            }<br>
        }</p>