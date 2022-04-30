Differences:

## C#

* [Codes by NSwag](https://github.com/zijianhuang/OpenApiExamples/blob/master/NSwag/PetShopCs/PetshopClient.cs)
* [Codes by OpenApiClientGen](https://github.com/zijianhuang/OpenApiExamples/blob/master/OpenApiClientGen/PetShopCSharp/PetAuto.cs)

1. Nswag generates all classes as partial, while OACG generates only client API container classes as partial. Reason: I would like the integrity of client models reflecting the service models published, so you won't mistakenly send a payload with extra properties which some services would hate; and for client API container, occasionally you may find a need to introduce a few more helper functions.
1. NSwag codes include directives of pragma to disable some CA rules, while OACG codes won't include such. Reason: It is a good practice to put the client API codes generated in a dedicated CSProj, and you simply don't apply CA to this project.
1. NSwag writes client API container classes first then models, while OACG puts models first. Reason: This is probably the default behavior of .NET CodeDOM, since svcutil.exe and XSD.exe have the same behaviors. And this is probably more natural, since apparently most developers would craft data models first, then model logic.
1. NSwag decorates each class with `[System.CodeDom.Compiler.GeneratedCode("NJsonSchema", "13.15.10.0 (NJsonSchema v10.6.10.0 (Newtonsoft.Json v13.0.0.0))")]`. Reason: As stated in MSDN: "The GeneratedCodeAttribute class can be used by code analysis tools to identify computer-generated code, and to provide an analysis based on the tool and the version of the tool that generated the code.". Since it is a good practice to put the client API codes generated in a dedicated CSProj, and you simply don't apply CA to this project.
1. NSwag decorate each property of some primitive types with `[Newtonsoft.Json.JsonProperty("id", Required = Newtonsoft.Json.Required.DisallowNull, NullValueHandling = Newtonsoft.Json.NullValueHandling.Ignore)]`. Reason: This is unnecessary, since .NET runtime along with global serializer settings could handle such instruction well without such attributes.
1. OACG has an option to decorate each class with data contract attributes. Reason: In WebApiClientGen, DataContractAttribute is the first class citizen of cherry picking, and opt-in is preferred, while the data models of the Web service are often used in Entity Framework Code First.
1. NSwag adds `public System.Collections.Generic.IDictionary<string, object> AdditionalProperties` to each base model class. Reason: Is this breaking POCO? What could be use cases?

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

The key difference is that NSwag will initialize baseUrl with the first value of the "servers/url". OACG expects HttpClient.BaseAddress is already assigned.

### GET

NSwag:
```c#
        /// <summary>
        /// Find pet by ID
        /// </summary>
        /// <param name="petId">ID of pet to return</param>
        /// <returns>successful operation</returns>
        /// <exception cref="ApiException">A server side error occurred.</exception>
        public virtual System.Threading.Tasks.Task<Pet> GetPetByIdAsync(long petId)
        {
            return GetPetByIdAsync(petId, System.Threading.CancellationToken.None);
        }

        /// <param name="cancellationToken">A cancellation token that can be used by other objects or threads to receive notice of cancellation.</param>
        /// <summary>
        /// Find pet by ID
        /// </summary>
        /// <param name="petId">ID of pet to return</param>
        /// <returns>successful operation</returns>
        /// <exception cref="ApiException">A server side error occurred.</exception>
        public virtual async System.Threading.Tasks.Task<Pet> GetPetByIdAsync(long petId, System.Threading.CancellationToken cancellationToken)
        {
            if (petId == null)
                throw new System.ArgumentNullException("petId");

            var urlBuilder_ = new System.Text.StringBuilder();
            urlBuilder_.Append(BaseUrl != null ? BaseUrl.TrimEnd('/') : "").Append("/pet/{petId}");
            urlBuilder_.Replace("{petId}", System.Uri.EscapeDataString(ConvertToString(petId, System.Globalization.CultureInfo.InvariantCulture)));

            var client_ = _httpClient;
            var disposeClient_ = false;
            try
            {
                using (var request_ = new System.Net.Http.HttpRequestMessage())
                {
                    request_.Method = new System.Net.Http.HttpMethod("GET");
                    request_.Headers.Accept.Add(System.Net.Http.Headers.MediaTypeWithQualityHeaderValue.Parse("application/json"));

                    PrepareRequest(client_, request_, urlBuilder_);

                    var url_ = urlBuilder_.ToString();
                    request_.RequestUri = new System.Uri(url_, System.UriKind.RelativeOrAbsolute);

                    PrepareRequest(client_, request_, url_);

                    var response_ = await client_.SendAsync(request_, System.Net.Http.HttpCompletionOption.ResponseHeadersRead, cancellationToken).ConfigureAwait(false);
                    var disposeResponse_ = true;
                    try
                    {
                        var headers_ = System.Linq.Enumerable.ToDictionary(response_.Headers, h_ => h_.Key, h_ => h_.Value);
                        if (response_.Content != null && response_.Content.Headers != null)
                        {
                            foreach (var item_ in response_.Content.Headers)
                                headers_[item_.Key] = item_.Value;
                        }

                        ProcessResponse(client_, response_);

                        var status_ = (int)response_.StatusCode;
                        if (status_ == 200)
                        {
                            var objectResponse_ = await ReadObjectResponseAsync<Pet>(response_, headers_, cancellationToken).ConfigureAwait(false);
                            if (objectResponse_.Object == null)
                            {
                                throw new ApiException("Response was null which was not expected.", status_, objectResponse_.Text, headers_, null);
                            }
                            return objectResponse_.Object;
                        }
                        else
                        if (status_ == 400)
                        {
                            string responseText_ = ( response_.Content == null ) ? string.Empty : await response_.Content.ReadAsStringAsync().ConfigureAwait(false);
                            throw new ApiException("Invalid ID supplied", status_, responseText_, headers_, null);
                        }
                        else
                        if (status_ == 404)
                        {
                            string responseText_ = ( response_.Content == null ) ? string.Empty : await response_.Content.ReadAsStringAsync().ConfigureAwait(false);
                            throw new ApiException("Pet not found", status_, responseText_, headers_, null);
                        }
                        else
                        {
                            var responseData_ = response_.Content == null ? null : await response_.Content.ReadAsStringAsync().ConfigureAwait(false);
                            throw new ApiException("The HTTP status code of the response was not expected (" + status_ + ").", status_, responseData_, headers_, null);
                        }
                    }
                    finally
                    {
                        if (disposeResponse_)
                            response_.Dispose();
                    }
                }
            }
            finally
            {
                if (disposeClient_)
                    client_.Dispose();
            }
        }
```

OACG:
```c#
/// <summary>
/// Find pet by ID
/// Returns a single pet
/// GetPetById pet/{petId}
/// </summary>
/// <param name="petId">ID of pet to return</param>
/// <returns>successful operation</returns>
public async Task<Pet> GetPetByIdAsync(long petId, System.Threading.CancellationToken cancellationToken)
{
	var requestUri = "pet/"+petId;
	using (var httpRequestMessage = new HttpRequestMessage(HttpMethod.Get, requestUri))
	{
	var responseMessage = await client.SendAsync(httpRequestMessage, cancellationToken);
	try
	{
		responseMessage.EnsureSuccessStatusCodeEx();
		var stream = await responseMessage.Content.ReadAsStreamAsync();
		using (JsonReader jsonReader = new JsonTextReader(new System.IO.StreamReader(stream)))
		{
		var serializer = JsonSerializer.Create(jsonSerializerSettings);
		return serializer.Deserialize<Pet>(jsonReader);
		}
	}
	finally
	{
		responseMessage.Dispose();
	}
	}
}
```

While codes generated by OACG is much shorter and neater, the codes does not compromise the ability of manipulating request headers and handling HTTP response errors.

On the other hand, Nswag generates codes handling certain HTTP status codes, according to:
```yaml
      responses:
        '200':
          description: successful operation
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Pet'
            application/xml:
              schema:
                $ref: '#/components/schemas/Pet'
        '400':
          description: Invalid ID supplied
        '404':
          description: Pet not found
```
This is unnecessary, and is actually a design defect. The definition declares the behaviors of the service with messages in English. If you are the service vendor and would generate the service codes according to this YAML, then it is appropriate to read such definition and generate codes throwing respective HTTP error statuses. Otherwise, you may be in trouble if the service is multilingual, while the OpenApi definitions define error messages in English. For example, OpenApi definitions from eBay API define messages only in English while eBay is multilingual. Also, the service vendor may likely alter the error message a little bit without releasing a new OpenApi definition file, then your client application could lose out the changes. Even if the vendor does release a new definition file, there's could be a period before you can update your client app, and in the period your app loses out the changes. In short, those unnecessary codes yield no benefit and may bring a lot potential troubles.

### Dependencies

NSwag generated codes explicitly depend on more .NET basic assemblies, due to its complex low level codes. Extra:
* System.Linq.Expressions
* System.ObjectModel
* System.Collections

Anyway, in .NET, Microsoft.NETCore.App includes them all.



## Angular TypeScript

[Codes by NSwag](https://github.com/zijianhuang/OpenApiExamples/blob/master/NSwag/PetShopNg/PetshopClient.ts)
[Codes by OpenApiClientGen](https://github.com/zijianhuang/OpenApiExamples/blob/master/OpenApiClientGen/PetShopNG/ClientApiAuto.ts)

1. NSWag supports data models to classes, interfaces or both, while OACG supports only interfaces. And when Namespace is selected, the generated codes do not export the namespace, so you have to manually modify the generated codes to export the namespace.
1. OCAG describes data constraints in doc comments.

Apart from these, the data models codes generated look pretty similar.

For client API codes, the codes generated by OpenApiClientGen is much shorter, and better for HTTP request manipulation and response handling.

### Initialize HttpClient, base URL

NSwag:
```js
    private http: HttpClient;
    private baseUrl: string;
    protected jsonParseReviver: ((key: string, value: any) => any) | undefined = undefined;

    constructor(@Inject(HttpClient) http: HttpClient, @Optional() @Inject(API_BASE_URL) baseUrl?: string) {
        this.http = http;
        this.baseUrl = baseUrl !== undefined && baseUrl !== null ? baseUrl : "//petstore.swagger.io/v2";
    }
```

OACG:
```js
constructor(@Inject('baseUri') private baseUri: string = location.protocol + '//' + location.hostname + (location.port ? ':' + location.port : '') + '/', private http: HttpClient) {
}
```


### GET

NSwag:
```js
    /**
     * Find pet by ID
     * @param petId ID of pet to return
     * @return successful operation
     */
    getPetById(petId: number): Observable<Pet> {
        let url_ = this.baseUrl + "/pet/{petId}";
        if (petId === undefined || petId === null)
            throw new Error("The parameter 'petId' must be defined.");
        url_ = url_.replace("{petId}", encodeURIComponent("" + petId));
        url_ = url_.replace(/[?&]$/, "");

        let options_ : any = {
            observe: "response",
            responseType: "blob",
            headers: new HttpHeaders({
                "Accept": "application/json"
            })
        };

        return this.http.request("get", url_, options_).pipe(_observableMergeMap((response_ : any) => {
            return this.processGetPetById(response_);
        })).pipe(_observableCatch((response_: any) => {
            if (response_ instanceof HttpResponseBase) {
                try {
                    return this.processGetPetById(response_ as any);
                } catch (e) {
                    return _observableThrow(e) as any as Observable<Pet>;
                }
            } else
                return _observableThrow(response_) as any as Observable<Pet>;
        }));
    }

    protected processGetPetById(response: HttpResponseBase): Observable<Pet> {
        const status = response.status;
        const responseBlob =
            response instanceof HttpResponse ? response.body :
            (response as any).error instanceof Blob ? (response as any).error : undefined;

        let _headers: any = {}; if (response.headers) { for (let key of response.headers.keys()) { _headers[key] = response.headers.get(key); }}
        if (status === 200) {
            return blobToText(responseBlob).pipe(_observableMergeMap(_responseText => {
            let result200: any = null;
            result200 = _responseText === "" ? null : JSON.parse(_responseText, this.jsonParseReviver) as Pet;
            return _observableOf(result200);
            }));
        } else if (status === 400) {
            return blobToText(responseBlob).pipe(_observableMergeMap(_responseText => {
            return throwException("Invalid ID supplied", status, _responseText, _headers);
            }));
        } else if (status === 404) {
            return blobToText(responseBlob).pipe(_observableMergeMap(_responseText => {
            return throwException("Pet not found", status, _responseText, _headers);
            }));
        } else if (status !== 200 && status !== 204) {
            return blobToText(responseBlob).pipe(_observableMergeMap(_responseText => {
            return throwException("An unexpected server error occurred.", status, _responseText, _headers);
            }));
        }
        return _observableOf<Pet>(null as any);
    }
```

OACG:
```js
/**
 * Find pet by ID
 * Returns a single pet
 * Get pet/{petId}
 * @param {number} petId ID of pet to return
 * @return {Pet} successful operation
 */
GetPetById(petId: number, headersHandler?: () => HttpHeaders): Observable<Pet> {
	return this.http.get<Pet>(this.baseUri + 'pet/' + petId, { headers: headersHandler ? headersHandler() : undefined });
}

```

### POST

NSwag:
```js
    /**
     * Add a new pet to the store
     * @param body (optional) 
     * @param accept_Language (optional) The language you prefer for messages. Supported values are en-AU, en-CA, en-GB, en-US
     * @param cookieParam Some cookie
     */
    addPet(body: any | undefined, accept_Language: string | undefined, cookieParam: number): Observable<void> {
        let url_ = this.baseUrl + "/pet";
        url_ = url_.replace(/[?&]$/, "");

        const content_ = JSON.stringify(body);

        let options_ : any = {
            body: content_,
            observe: "response",
            responseType: "blob",
            headers: new HttpHeaders({
                "Accept-Language": accept_Language !== undefined && accept_Language !== null ? "" + accept_Language : "",
                "Content-Type": "application/json",
            })
        };

        return this.http.request("post", url_, options_).pipe(_observableMergeMap((response_ : any) => {
            return this.processAddPet(response_);
        })).pipe(_observableCatch((response_: any) => {
            if (response_ instanceof HttpResponseBase) {
                try {
                    return this.processAddPet(response_ as any);
                } catch (e) {
                    return _observableThrow(e) as any as Observable<void>;
                }
            } else
                return _observableThrow(response_) as any as Observable<void>;
        }));
    }

    protected processAddPet(response: HttpResponseBase): Observable<void> {
        const status = response.status;
        const responseBlob =
            response instanceof HttpResponse ? response.body :
            (response as any).error instanceof Blob ? (response as any).error : undefined;

        let _headers: any = {}; if (response.headers) { for (let key of response.headers.keys()) { _headers[key] = response.headers.get(key); }}
        if (status === 405) {
            return blobToText(responseBlob).pipe(_observableMergeMap(_responseText => {
            return throwException("Invalid input", status, _responseText, _headers);
            }));
        } else if (status !== 200 && status !== 204) {
            return blobToText(responseBlob).pipe(_observableMergeMap(_responseText => {
            return throwException("An unexpected server error occurred.", status, _responseText, _headers);
            }));
        }
        return _observableOf<void>(null as any);
    }
```

OACG:
```js
/**
 * Add a new pet to the store
 * Add new pet to the store inventory.
 * Post pet
 * @param {Pet} requestBody Pet object that needs to be added to the store
 * @return {void} 
 */
AddPet(requestBody: Pet, headersHandler?: () => HttpHeaders): Observable<HttpResponse<string>> {
	return this.http.post(this.baseUri + 'pet', JSON.stringify(requestBody), { headers: headersHandler ? headersHandler().append('Content-Type', 'application/json;charset=UTF-8') : new HttpHeaders({ 'Content-Type': 'application/json;charset=UTF-8' }), observe: 'response', responseType: 'text' });
}
```

### Dependencies

NSwag generated codes explicitly depend on more JS libraries, due to its complex low level codes.

NSwag:
```js
import { mergeMap as _observableMergeMap, catchError as _observableCatch } from 'rxjs/operators';
import { Observable, throwError as _observableThrow, of as _observableOf } from 'rxjs';
import { Injectable, Inject, Optional, InjectionToken } from '@angular/core';
import { HttpClient, HttpHeaders, HttpResponse, HttpResponseBase } from '@angular/common/http';
```

OACG:
```js
import { Injectable, Inject } from '@angular/core';
import { HttpClient, HttpHeaders, HttpResponse } from '@angular/common/http';
import { Observable } from 'rxjs';
```