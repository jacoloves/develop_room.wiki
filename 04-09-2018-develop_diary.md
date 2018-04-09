たかがテキストボックスから入力されたデータをDBに登録するのにここまで苦労するとは。
PHPに鞍替えしたい。
◆挿入モードに変更
`<asp:FormView ID="FormView1" runat="server" DataKeyNames="Id" DataSourceID="SqlDataSource1" DefaultMode="Insert">`

◆修正した場所（これでテキストボックスと登録ボタンのみにした）
`<InsertItemTemplate>
                    <%-- コメントアウト箇所はデフォルトでFormViewに設定される --%>
                    <%-- 
                    Id:
                    <asp:TextBox ID="IdTextBox" runat="server" Text='<%# Bind("Id") %>' />
                    <br />
                    coment:
                    <asp:TextBox ID="comentTextBox" runat="server" Text='<%# Bind("coment") %>' />
                    <br />
                    <asp:LinkButton ID="InsertButton" runat="server" CausesValidation="True" CommandName="Insert" Text="挿入" />
                    &nbsp;<asp:LinkButton ID="InsertCancelButton" runat="server" CausesValidation="False" CommandName="Cancel" Text="キャンセル" />
                    --%>
                    <asp:TextBox ID="comentTextBox" runat="server" Text='<%# Bind("coment") %>' />
                    <asp:Button ID="InsertButton" runat="server" CausesValidation="True" CommandName="Insert" Text="登録" />
                </InsertItemTemplate>`