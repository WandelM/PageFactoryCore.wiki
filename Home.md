Welcome to the PageFactoryCore wiki!

How to use PageFacroty ?

1. Make page object model which inherits from IPage interface

`public PageObjectModel : IPage'
'{'
'//PageObjectModel implementation'
'}`

2. In your test class make PageFactory object and pass WebDriver instance into it. Example (test framework NUnit):

`[TestFixture]'
'public TestClass'
'{'
'public PageFactory Pages { get; private set; }'

'[OneTimeSetUp]'
'public void OneTimeSetUp()'
'{'
'//For example we create chromedriver'
'var driver = new Chromedriver();'
'Pages = new PageFactory(driver)'
'}'
'// Rest of Test Class'
'}`

3. Use PageFactory in Test methods

`[TestFixture]'
'public TestClass'
'{'
'...'
'[Test]'
'public void TestMethod()'
'{'
'Pages.GetPage<YourPageObjectClass>.YourMethod();'
'}'
'...'
'}`