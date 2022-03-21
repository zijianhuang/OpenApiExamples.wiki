Differences:

## C#

1. Nswag generates all classes as partial, while OACG generates only client API container classes as partial. Reason: I would like the integrity of client models reflecting the service models published, so you won't mistakenly send a payload with extra properties which some services would hate; and for client API container, occasionally you may find a need to introduce a few more helper functions.
1. NSwag codes include directives of pragma to disable some CA rules, while OACG codes won't include such. Reason: It is a good practice to put the client API codes generated in a dedicated CSProj, and you simply don't apply CA to this project.
1. NSwag writes client API container classes first then models, while OACG puts models first. Reason: This is probably the default behavior of .NET CodeDOM, since svcutil.exe and XSD.exe have the same behaviors.
1. NSwag decorates each class with `[System.CodeDom.Compiler.GeneratedCode("NJsonSchema", "13.15.10.0 (NJsonSchema v10.6.10.0 (Newtonsoft.Json v13.0.0.0))")]`. Reason: As stated in MSDN: "The GeneratedCodeAttribute class can be used by code analysis tools to identify computer-generated code, and to provide an analysis based on the tool and the version of the tool that generated the code.". Since it is a good practice to put the client API codes generated in a dedicated CSProj, and you simply don't apply CA to this project.

### Initialize HttpClient, base URL and jsonSerializerSettings

NSwag:

```c#
        private string _baseUrl = "//petstore.swagger.io/v2";
        private System.Net.Http.HttpClient _httpClient;
        private System.Lazy<Newtonsoft.Json.JsonSerializerSettings> _settings;

        public Client(System.Net.Http.HttpClient httpClient)
        {
            _httpClient = httpClient;
            _settings = new System.Lazy<Newtonsoft.Json.JsonSerializerSettings>(CreateSerializerSettings);
        }

        private Newtonsoft.Json.JsonSerializerSettings CreateSerializerSettings()
        {
            var settings = new Newtonsoft.Json.JsonSerializerSettings();
            UpdateJsonSerializerSettings(settings);
            return settings;
        }

        public string BaseUrl
        {
            get { return _baseUrl; }
            set { _baseUrl = value; }
        }

        public Newtonsoft.Json.JsonSerializerSettings JsonSerializerSettings { get { return _settings.Value; } }
```

OACG:

```c#
	private System.Net.Http.HttpClient client;
	
	private JsonSerializerSettings jsonSerializerSettings;
	
	public PetClient(System.Net.Http.HttpClient client, JsonSerializerSettings jsonSerializerSettings=null)
	{
		if (client == null)
			throw new ArgumentNullException("Null HttpClient.", "client");

		if (client.BaseAddress == null)
			throw new ArgumentNullException("HttpClient has no BaseAddress", "client");

		this.client = client;
		this.jsonSerializerSettings = jsonSerializerSettings;
	}
```