The Batch Command function allows you to put your commands in a list<t> and the function will run these tests and return the same list back but with results and if the test passed or not or if there was an exception in the test.  This list also allows you to tag in a test description that you use for a details list of results on the test.  Paired with the GenerateResults function will return the step number, the test name, and if it passed or not.  If there are results from a text grab or text compare or even the exceptions, it will show up in the test results so you can know which section failed.

### Example

`string softwareMenu = "//ul[@id='jetmenu']/li[3]/a";`
`List<BatchCommandList> cmd = new List<BatchCommandList>();`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click, UseCommand  = GeneralActions.UseCommand.WaitFound,`
                `ElementName = softwareMenu, FindBy = GeneralActions.FindBy.XPath, TestName = @"Click On Windows App Menu"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = "My Gun Collection",`
                `FindBy = GeneralActions.FindBy.LinkText,`
                `TestName = "Click on the My Gun Collection link"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = softwareMenu,`
                `FindBy = GeneralActions.FindBy.XPath,`
                `TestName = @"Click On Windows App Menu"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = "My Loaders Log",`
                `FindBy = GeneralActions.FindBy.LinkText,`
                `TestName = @"Click on the My Loaders Log Link"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = softwareMenu,`
                `FindBy = GeneralActions.FindBy.XPath,`
                `TestName = @"Click On Windows App Menu"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = "File Renamer Utility",`
                `FindBy = GeneralActions.FindBy.LinkText,`
                `TestName = "Click on the File Renamer Utility"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = softwareMenu,`
                `FindBy = GeneralActions.FindBy.XPath,`
                `TestName = @"Click On Windows App Menu"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = "BurnPad",`
                `FindBy = GeneralActions.FindBy.LinkText,`
                `TestName = "Click on BurnPad Link"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = "//ul[@id='jetmenu']/li[7]/a",`
                `FindBy = GeneralActions.FindBy.XPath,`
                `TestName = "Click on Support Menu"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = "Contact",`
                `FindBy = GeneralActions.FindBy.LinkText,`
                `TestName = "Select Contact Option from menu"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.SendKeys,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = "MainContent_txtName",`
                `FindBy = GeneralActions.FindBy.Id,`
                `SendKeys = "Jimmy Pop Corn Batch",`
                `TestName = "Send Name to Text Box"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.SendKeys,`
                `UseCommand = GeneralActions.UseCommand.Find,`
                `ElementName = "MainContent_txteMail",`
                `FindBy = GeneralActions.FindBy.Id,`
                `SendKeys = "joe.mireles@burnsoft.net",`
                `TestName = "Send email to text box"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.SendKeys,`
                `UseCommand = GeneralActions.UseCommand.Find,`
                `ElementName = "MainContent_txtMsg",`
                `FindBy = GeneralActions.FindBy.Id,`
                `SendKeys = "Make Software Great Again in Batch",`
                `TestName = "Send the message to the text box"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.Find,`
                `ElementName = "MainContent_btnSend",`
                `FindBy = GeneralActions.FindBy.Id,`
                `TestName = "Click on the send button"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Nothing,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = "MainContent_Label4",`
                `FindBy = GeneralActions.FindBy.Id,`
                `TestName = "Wait for response label"`
            `});`

            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = softwareMenu,`
                `FindBy = GeneralActions.FindBy.XPath,`
                `TestName = @"Click On Windows App Menu"`
            `});`
            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Click,`
                `UseCommand = GeneralActions.UseCommand.WaitFound,`
                `ElementName = "My Gun Collection",`
                `FindBy = GeneralActions.FindBy.LinkText,`
                `TestName = "Click on the My Gun Collection link"`
            `});`

            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Nothing,`
                `UseCommand = GeneralActions.UseCommand.GetTextValue,`
                `ElementName = "//h3/span",`
                `FindBy = GeneralActions.FindBy.XPath,`
                `TestName = "Get Price of My Gun Collector Software"`
            `});`

            `cmd.Add(new BatchCommandList()`
            `{`
                `Actions = GeneralActions.MyAction.Nothing,`
                `UseCommand = GeneralActions.UseCommand.GetTestValueAndCompare,`
                `ElementName = "//h3/span",`
                `FindBy = GeneralActions.FindBy.XPath,`
                `TestName = "Get Price of My Gun Collector Software and Compare to exptected Version",`
                `ExpectedReturnedValue = "9.99"`
            `});`

            `List<BatchCommandList> value =  Ca.RunBatchCommands(cmd, out var errOut);`

            `int testNumber = 1;`
            `foreach (BatchCommandList v in value)`
            `{`
                `string passfailed = v.PassedFailed ? "PASSED" : "FAILED";`
                `TestContext.WriteLine($"{testNumber}.) {passfailed} - {v.TestName}");`
                `TestContext.WriteLine(v.ReturnedValue);`
                `testNumber++;`
            `}`
