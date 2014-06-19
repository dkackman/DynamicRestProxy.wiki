The portable version of this code has both a client class and a proxy class that use [System.Net.Http.HttpClient](http://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx) for communication.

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

