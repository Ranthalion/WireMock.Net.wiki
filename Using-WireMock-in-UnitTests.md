# WireMock with your favorite UnitTest framework
Obviously you can use your favorite test framework and use WireMock.Net within your tests. In order to avoid flaky tests you should:
  - let WireMock.Net choose ports dynamically . It might seem common sense, avoid hard coded ports in your tests!
  - clean up the request log or shutdown the server at the end of each test

Below a simple example using Nunit and NFluent test assertion library:
```cs
[SetUp]
public void StartMockServer()
{
    _server = WireMockServer.Start();
}

[Test]
public async void Should_respond_to_request()
{
   // Assign
   _sut = new SomeComponentDoingHttpCalls();

  _server
    .Given(Request.Create().WithPath("/foo").UsingGet())
    .RespondWith(
      Response.Create()
        .WithStatusCode(200)
        .WithBody(@"{ ""msg"": ""Hello world!"" }")
    );

  // Act
  var response = _sut.DoSomething();
    
  // Assert
  Check.That(response).IsEqualTo(EXPECTED_RESULT);
}

[TearDown]
public void ShutdownServer()
{
    _server.Stop();
}
```

For some more examples: see https://github.com/bredah/csharp-wiremock