The portable version of this code has both a client class and a proxy class that use [System.Net.Http.HttpClient](http://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx) for communication.

The [DynamicRestClient](https://github.com/dkackman/DynamicRestProxy/blob/master/DynamicRestProxy.Portable/DynamicRestClient.cs) encapsulates the HttpClient instance and makes some assumptions about how to configure it to support the most common ways Rest APIs are constructed. An HttpClient is created for each verb invocation. Calling code does not need to worry about lifetime management or disposal.

            dynamic client = new DynamicRestClient("http://dev.virtualearth.net/REST/v1/");

            var result = await client.Locations.get(postalCode: "55116", countryRegion: "US", key: CredentialStore.Key("bing"));

            Assert.AreEqual(result.statusCode, 200);
            Assert.IsTrue(result.resourceSets.Count > 0);
            Assert.IsTrue(result.resourceSets[0].resources.Count > 0);

            var r = result.resourceSets[0].resources[0].point.coordinates;
            Assert.IsTrue((44.9108238220215).AboutEqual((double)r[0]));
            Assert.IsTrue((-93.1702041625977).AboutEqual((double)r[1]));

The DynamicRestClient constructor has an optional parameter where calling code can supply default parameters and headers.

            var defaults = new DynamicRestClientDefaults();
            defaults.DefaultParameters.Add("key", CredentialStore.Key("bing"));

            dynamic client = new DynamicRestClient("http://dev.virtualearth.net/REST/v1/", defaults);

            var result = await client.Locations.get(postalCode: "55116", countryRegion: "US");

And finally the DynamicRestClient constructor can also take an optional callback method so calling code can perform any final configuration of an HttpRequest immediately before its invocation. If supplied this callback will called before each invocation of an http request.

            dynamic proxy = new DynamicRestClient("https://www.googleapis.com/oauth2/v1/userinfo", null, async request =>
                {
                    var token = await _oauth2Service.GetAccessToken();
                    request.Headers.Authorization = new AuthenticationHeaderValue("OAuth", token);
                });

The [HttpClientProxy](https://github.com/dkackman/DynamicRestProxy/blob/master/DynamicRestProxy.Portable/HttpClientProxy.cs) on the other hand wraps an HttpClient instance created and configured in the calling code. It allows for the more control over the setup of the HttpClient but therefore requires more code. Calling code is responsible for the lifetime and disposal of the HttpClient.

            var handler = new HttpClientHandler();
            if (handler.SupportsAutomaticDecompression)
            {
                handler.AutomaticDecompression = DecompressionMethods.GZip | DecompressionMethods.Deflate;
            }

            using (var client = new HttpClient(handler, true))
            {
                client.BaseAddress = new Uri("http://dev.virtualearth.net/REST/v1/");

                string key = CredentialStore.Key("bing");

                dynamic proxy = new HttpClientProxy(client);
                var result = await proxy.Locations.get(postalCode: "55116", countryRegion: "US", key: key);

                Assert.AreEqual(result.statusCode, 200);
                Assert.IsTrue(result.resourceSets.Count > 0);
                Assert.IsTrue(result.resourceSets[0].resources.Count > 0);

                var r = result.resourceSets[0].resources[0].point.coordinates;
                Assert.IsTrue((44.9108238220215).AboutEqual((double)r[0]));
                Assert.IsTrue((-93.1702041625977).AboutEqual((double)r[1]));
            }

