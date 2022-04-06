This is an extension to [Compare with NSwag through Pet.yaml](Compare-with-NSwag-through-Pet.yaml).
Medicare Online Web Service is one of the Web services operated by Services Australia of Australian Government. It provides a set of YAML files for software vendors to interact with the Web services.

[YAML for Specialist DVA Claim](https://github.com/zijianhuang/OpenApiExamples/blob/master/mcp3.yaml):
```yaml
  /mcp/dvaclaim/specialist/v1:
    post:
      summary: This is the request
      requestBody:
        $ref: "#/components/requestBodies/DVAClaimRequestType"
      responses:
        "200":
          description: successful operation
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/DVAClaimResponseType"
        "400":
          description: server cannot or will not process the request
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ServiceMessagesType"
      operationId: mcp-dva-claim-specialist@1-eigw
    parameters:
      - $ref: "#/components/parameters/Authorization"
      - $ref: "#/components/parameters/dhs-auditId"
      - $ref: "#/components/parameters/dhs-subjectId"
      - $ref: "#/components/parameters/dhs-messageId"
      - $ref: "#/components/parameters/dhs-auditIdType"
      - $ref: "#/components/parameters/dhs-correlationId"
      - $ref: "#/components/parameters/dhs-productId"
      - $ref: "#/components/parameters/dhs-subjectIdType"
...
...
```

## C#

* [Codes by NSwag](https://github.com/zijianhuang/OpenApiExamples/blob/master/NSwag/McpCs/NswagClient.cs)
* [Codes by OpenApiclientGen](https://github.com/zijianhuang/OpenApiExamples/blob/master/OpenApiClientGen/McpCS/McpAuto.cs)



### HTTP Request Headers

NSwag:
```c#
        /// <summary>
        /// This is the request
        /// </summary>
        /// <param name="authorization">JWT header for authorization</param>
        /// <param name="dhs_auditId">DHS Audit ID</param>
        /// <param name="dhs_subjectId">DHS Subject ID</param>
        /// <param name="dhs_messageId">DHS Message ID</param>
        /// <param name="dhs_auditIdType">DHS Audit Type</param>
        /// <param name="dhs_correlationId">DHS Correlation ID</param>
        /// <param name="dhs_productId">DHS Product ID</param>
        /// <param name="dhs_subjectIdType">DHS Subject ID Type</param>
        /// <returns>successful operation</returns>
        /// <exception cref="ApiException">A server side error occurred.</exception>
        public virtual System.Threading.Tasks.Task<DVAClaimResponseType> McpDvaClaimSpecialist(object body, string authorization, string dhs_auditId, string dhs_subjectId, string dhs_messageId, string dhs_auditIdType, string dhs_correlationId, string dhs_productId, string dhs_subjectIdType)
        {
            return McpDvaClaimSpecialist(body, authorization, dhs_auditId, dhs_subjectId, dhs_messageId, dhs_auditIdType, dhs_correlationId, dhs_productId, dhs_subjectIdType, System.Threading.CancellationToken.None);
        }

        /// <param name="cancellationToken">A cancellation token that can be used by other objects or threads to receive notice of cancellation.</param>
        /// <summary>
        /// This is the request
        /// </summary>
        /// <param name="authorization">JWT header for authorization</param>
        /// <param name="dhs_auditId">DHS Audit ID</param>
        /// <param name="dhs_subjectId">DHS Subject ID</param>
        /// <param name="dhs_messageId">DHS Message ID</param>
        /// <param name="dhs_auditIdType">DHS Audit Type</param>
        /// <param name="dhs_correlationId">DHS Correlation ID</param>
        /// <param name="dhs_productId">DHS Product ID</param>
        /// <param name="dhs_subjectIdType">DHS Subject ID Type</param>
        /// <returns>successful operation</returns>
        /// <exception cref="ApiException">A server side error occurred.</exception>
        public virtual async System.Threading.Tasks.Task<DVAClaimResponseType> McpDvaClaimSpecialist(object body, string authorization, string dhs_auditId, string dhs_subjectId, string dhs_messageId, string dhs_auditIdType, string dhs_correlationId, string dhs_productId, string dhs_subjectIdType, System.Threading.CancellationToken cancellationToken)
        {
            var urlBuilder_ = new System.Text.StringBuilder();
            urlBuilder_.Append(BaseUrl != null ? BaseUrl.TrimEnd('/') : "").Append("/mcp/dvaclaim/specialist/v1");

            var client_ = _httpClient;
            var disposeClient_ = false;
            try
            {
                using (var request_ = new System.Net.Http.HttpRequestMessage())
                {

                    if (authorization == null)
                        throw new System.ArgumentNullException("authorization");
                    request_.Headers.TryAddWithoutValidation("Authorization", ConvertToString(authorization, System.Globalization.CultureInfo.InvariantCulture));

                    if (dhs_auditId == null)
                        throw new System.ArgumentNullException("dhs_auditId");
                    request_.Headers.TryAddWithoutValidation("dhs-auditId", ConvertToString(dhs_auditId, System.Globalization.CultureInfo.InvariantCulture));

                    if (dhs_subjectId == null)
                        throw new System.ArgumentNullException("dhs_subjectId");
                    request_.Headers.TryAddWithoutValidation("dhs-subjectId", ConvertToString(dhs_subjectId, System.Globalization.CultureInfo.InvariantCulture));

                    if (dhs_messageId == null)
                        throw new System.ArgumentNullException("dhs_messageId");
                    request_.Headers.TryAddWithoutValidation("dhs-messageId", ConvertToString(dhs_messageId, System.Globalization.CultureInfo.InvariantCulture));

                    if (dhs_auditIdType == null)
                        throw new System.ArgumentNullException("dhs_auditIdType");
                    request_.Headers.TryAddWithoutValidation("dhs-auditIdType", ConvertToString(dhs_auditIdType, System.Globalization.CultureInfo.InvariantCulture));

                    if (dhs_correlationId == null)
                        throw new System.ArgumentNullException("dhs_correlationId");
                    request_.Headers.TryAddWithoutValidation("dhs-correlationId", ConvertToString(dhs_correlationId, System.Globalization.CultureInfo.InvariantCulture));

                    if (dhs_productId == null)
                        throw new System.ArgumentNullException("dhs_productId");
                    request_.Headers.TryAddWithoutValidation("dhs-productId", ConvertToString(dhs_productId, System.Globalization.CultureInfo.InvariantCulture));

                    if (dhs_subjectIdType == null)
                        throw new System.ArgumentNullException("dhs_subjectIdType");
                    request_.Headers.TryAddWithoutValidation("dhs-subjectIdType", ConvertToString(dhs_subjectIdType, System.Globalization.CultureInfo.InvariantCulture));
                    var content_ = new System.Net.Http.StringContent(Newtonsoft.Json.JsonConvert.SerializeObject(body, _settings.Value));
                    content_.Headers.ContentType = System.Net.Http.Headers.MediaTypeHeaderValue.Parse("application/json");
                    request_.Content = content_;
                    request_.Method = new System.Net.Http.HttpMethod("POST");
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
                            var objectResponse_ = await ReadObjectResponseAsync<DVAClaimResponseType>(response_, headers_, cancellationToken).ConfigureAwait(false);
                            if (objectResponse_.Object == null)
                            {
                                throw new ApiException("Response was null which was not expected.", status_, objectResponse_.Text, headers_, null);
                            }
                            return objectResponse_.Object;
                        }
                        else
                        if (status_ == 400)
                        {
                            var objectResponse_ = await ReadObjectResponseAsync<ServiceMessagesType>(response_, headers_, cancellationToken).ConfigureAwait(false);
                            if (objectResponse_.Object == null)
                            {
                                throw new ApiException("Response was null which was not expected.", status_, objectResponse_.Text, headers_, null);
                            }
                            throw new ApiException<ServiceMessagesType>("server cannot or will not process the request", status_, objectResponse_.Text, headers_, objectResponse_.Object, null);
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

For some reasons, NSwag could not give the POST body a proper type, but `object`.  However, with the same codegen settings, NSwag reads AirOne.yaml and EclipseOne.yaml well and generate proper POST body type in the function prototype.

OACG:
```c#
/// <summary>
/// This is the request
/// McpDvaClaimSpecialist mcp/dvaclaim/specialist/v1
/// </summary>
/// <returns>successful operation</returns>
public async Task<DVAClaimResponseType> DvaClaimSpecialistAsync(DVAClaimRequestType requestBody, Action<System.Net.Http.Headers.HttpRequestHeaders> handleHeaders = null)
{
	var requestUri = "mcp/dvaclaim/specialist/v1";
	using (var httpRequestMessage = new HttpRequestMessage(HttpMethod.Post, requestUri))
	{
	using (var requestWriter = new System.IO.StringWriter())
	{
	var requestSerializer = JsonSerializer.Create(jsonSerializerSettings);
	requestSerializer.Serialize(requestWriter, requestBody);
	var content = new StringContent(requestWriter.ToString(), System.Text.Encoding.UTF8, "application/json");
	httpRequestMessage.Content = content;
	if (handleHeaders != null)
	{
		handleHeaders(httpRequestMessage.Headers);
	}

	var responseMessage = await client.SendAsync(httpRequestMessage);
	try
	{
		responseMessage.EnsureSuccessStatusCodeEx();
		var stream = await responseMessage.Content.ReadAsStreamAsync();
		using (JsonReader jsonReader = new JsonTextReader(new System.IO.StreamReader(stream)))
		{
		var serializer = JsonSerializer.Create(jsonSerializerSettings);
		return serializer.Deserialize<DVAClaimResponseType>(jsonReader);
		}
	}
	finally
	{
		responseMessage.Dispose();
	}
	}
	}
}
```

The YAML had defined that each API function should have some special request headers for authorization and other purposes. NSwag simply put these into the function prototypes. As you can imagine, the client application codes will have to repeat these headers in each call. There should be some more orthodox ways:

* For authorization, typically you would use HTTP interception. And .NET HttpClient, Angular Http service and JQuery Ajax, etc. provide built-in support for HTTP interception.
* For handling request headers if the Open API definition defines some, you may include "HandleHttpRequestHeaders": true in CodeGen.json when generating client API codes, and this will put a callback function at the end of the parameter list of the client API functions.

So your client application codes look cleaner and more focusing on business logic, while the technical details could be handled in HTTP interception and headers handling callback. For example:

```c#
Handler = new McpDelegatingHandler(Config);
...
services.AddHttpClient("demoMcp", c =>
{
	c.BaseAddress = baseUri;
	c.DefaultRequestHeaders.Add("Accept", "application/json");

}).AddHttpMessageHandler(() =>
{
	return Handler;
});

...

HttpClientFactory = provider.GetService<IHttpClientFactory>();
var httpClient = HttpClientFactory.CreateClient("demoMcp");
api = new McpClient(httpClient, JsonSettings);
...//the above is just a once-off setup
...//client application codes
var r = await api.DvaClaimSpecialistAsync(requestBody,
(headers) =>
{
	AddBasicHeaders(headers); headers.TryAddWithoutValidation("proda-clientId", prodaClientId);
	headers.TryAddWithoutValidation("dhs-subjectId", requestBody.Claim.MedicalEvent[0].Patient.VeteranMembership.VeteranNumber);
	headers.TryAddWithoutValidation("dhs-subjectIdType", "Veteran File Number");
});

```

`McpDelegatingHandler` handles PRODA authorization and basic Medicare Online request headers handling. And the callback function handles specific headers of the API function. And obviously it is easy to put the implementation of this callback to a reusable helper function, if you need to call this API function in multiple places of your application.

## Angular TypeScript

* [Codes by NSwag](https://github.com/zijianhuang/OpenApiExamples/blob/master/NSwag/McpNg/McpClient.ts)
* [Codes by OpenApiClientGen](https://github.com/zijianhuang/OpenApiExamples/blob/master/OpenApiClientGen/McpNG/ClientApiAuto.ts)

NSwag:
```js
    /**
     * This is the request
     * @param body (optional) 
     * @param authorization JWT header for authorization
     * @param dhs_auditId DHS Audit ID
     * @param dhs_subjectId DHS Subject ID
     * @param dhs_messageId DHS Message ID
     * @param dhs_auditIdType DHS Audit Type
     * @param dhs_correlationId DHS Correlation ID
     * @param dhs_productId DHS Product ID
     * @param dhs_subjectIdType DHS Subject ID Type
     * @return successful operation
     */
    mcpDvaClaimSpecialist(body: any | undefined, authorization: string, dhs_auditId: string, dhs_subjectId: string, dhs_messageId: string, dhs_auditIdType: string, dhs_correlationId: string, dhs_productId: string, dhs_subjectIdType: string): Observable<DVAClaimResponseType> {
        let url_ = this.baseUrl + "/mcp/dvaclaim/specialist/v1";
        url_ = url_.replace(/[?&]$/, "");

        const content_ = JSON.stringify(body);

        let options_ : any = {
            body: content_,
            observe: "response",
            responseType: "blob",
            headers: new HttpHeaders({
                "Authorization": authorization !== undefined && authorization !== null ? "" + authorization : "",
                "dhs-auditId": dhs_auditId !== undefined && dhs_auditId !== null ? "" + dhs_auditId : "",
                "dhs-subjectId": dhs_subjectId !== undefined && dhs_subjectId !== null ? "" + dhs_subjectId : "",
                "dhs-messageId": dhs_messageId !== undefined && dhs_messageId !== null ? "" + dhs_messageId : "",
                "dhs-auditIdType": dhs_auditIdType !== undefined && dhs_auditIdType !== null ? "" + dhs_auditIdType : "",
                "dhs-correlationId": dhs_correlationId !== undefined && dhs_correlationId !== null ? "" + dhs_correlationId : "",
                "dhs-productId": dhs_productId !== undefined && dhs_productId !== null ? "" + dhs_productId : "",
                "dhs-subjectIdType": dhs_subjectIdType !== undefined && dhs_subjectIdType !== null ? "" + dhs_subjectIdType : "",
                "Content-Type": "application/json",
                "Accept": "application/json"
            })
        };

        return this.http.request("post", url_, options_).pipe(_observableMergeMap((response_ : any) => {
            return this.processMcpDvaClaimSpecialist(response_);
        })).pipe(_observableCatch((response_: any) => {
            if (response_ instanceof HttpResponseBase) {
                try {
                    return this.processMcpDvaClaimSpecialist(response_ as any);
                } catch (e) {
                    return _observableThrow(e) as any as Observable<DVAClaimResponseType>;
                }
            } else
                return _observableThrow(response_) as any as Observable<DVAClaimResponseType>;
        }));
    }

    protected processMcpDvaClaimSpecialist(response: HttpResponseBase): Observable<DVAClaimResponseType> {
        const status = response.status;
        const responseBlob =
            response instanceof HttpResponse ? response.body :
            (response as any).error instanceof Blob ? (response as any).error : undefined;

        let _headers: any = {}; if (response.headers) { for (let key of response.headers.keys()) { _headers[key] = response.headers.get(key); }}
        if (status === 200) {
            return blobToText(responseBlob).pipe(_observableMergeMap((_responseText: string) => {
            let result200: any = null;
            result200 = _responseText === "" ? null : JSON.parse(_responseText, this.jsonParseReviver) as DVAClaimResponseType;
            return _observableOf(result200);
            }));
        } else if (status === 400) {
            return blobToText(responseBlob).pipe(_observableMergeMap((_responseText: string) => {
            let result400: any = null;
            result400 = _responseText === "" ? null : JSON.parse(_responseText, this.jsonParseReviver) as ServiceMessagesType;
            return throwException("server cannot or will not process the request", status, _responseText, _headers, result400);
            }));
        } else if (status !== 200 && status !== 204) {
            return blobToText(responseBlob).pipe(_observableMergeMap((_responseText: string) => {
            return throwException("An unexpected server error occurred.", status, _responseText, _headers);
            }));
        }
        return _observableOf(null as any);
    }
```

For some reasons, NSwag could not give the POST body a proper type, but `any`. 

OACG:
```js
/**
 * This is the request
 * Post mcp/dvaclaim/specialist/v1
 * @return {DVAClaimResponseType} successful operation
 */
McpDvaClaimSpecialist1Eigw(requestBody: DVAClaimRequestType, headersHandler?: () => HttpHeaders): Observable<DVAClaimResponseType> {
	return this.http.post<DVAClaimResponseType>(this.baseUri + 'mcp/dvaclaim/specialist/v1', JSON.stringify(requestBody), { headers: headersHandler ? headersHandler().append('Content-Type', 'application/json;charset=UTF-8') : new HttpHeaders({ 'Content-Type': 'application/json;charset=UTF-8' }) });
}
```