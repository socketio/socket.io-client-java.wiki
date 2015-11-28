when use custom SSL settings, you should add the following code, or you will failed
`HttpsURLConnection.setDefaultHostnameVerifier( new HostnameVerifier(){
                        public boolean verify(String string,SSLSession ssls) {
                            return true;
                        }
                    });`