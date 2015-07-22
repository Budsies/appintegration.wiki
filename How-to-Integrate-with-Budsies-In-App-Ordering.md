# Overview
Integration is based on usage of the UIWebView component, attaching actions on javascript events, and modifying headers of requests.

This is the flow of the Budsie purchase process:

1. User selects and image within your application and clicks a 'Create a Budsie' button (defined by you)
1. You prepare order details object, which contains user email, image and filename (Also we can pass as separate parameters)
1. You switch to the controller with UIWebView and pass order details object to it
1. After switch, open the initial url: http://www.budsies.com/budsies/integration/index?acc=*[affilate_account_code]*

    * Where [affilate_account_code] is your affiliate account code from the www.budsies.com, which will be used to track your referrals. You can get this code from your account page on the Budsies website (budsies.com/affiliates)

    * To display web page correctly you will need to send additional header with each request.

1. Further flow is controlled by the website. Webpages will be triggering events (details below) for your app to react to and return data back to the web page by calling javascript methods inside UIWebView and passing data as arguments. The events are as follows:
    * getAppName - call the app.views.mobileIntegrationAPI.setAppName('[app name]') js method and pass application name as the argument. App name will be displayed in the title of the webpage and on buttons
    * getOrderData - used to fetch initial order details (when user is coming to the web page by clicking on the 'Create Budsie' button in the application. Call app.views.mobileIntegrationAPI.setOrderData(email, image, filename') if you still have order data and pass user email, image in form of dataURI string and filename. Then clear the order data object.
    * getArtwork - is triggered when user presses the 'Replace from [App Name]' button. Please show dialog, which will allow to choose image from the application, and then call the app.views.mobileIntegrationAPI.setArtwork(image, filename) js method with the selected image (in dataURI string form again).
    * returnToTheApp - just close the UIWebView and go back to the previous screen.
1. Please add new controller and place the UIWebView component on it. UIWebView should be full screen.

Please check our simple demo app for example source code.

## Adding Header to requests
Add the following header:
`App-ID = BudsiesMobileIntegrationApp`

You should use delegate method of the UIWebView component: UIWebViewDelegate - (BOOL)webView: shouldStartLoadWithRequest: navigationType: (don't forget to specify, that controller is implementing the UIWebViewDelegate protocol)

    - (BOOL)webView:(UIWebView *)webView shouldStartLoadWithRequest:(NSURLRequest *)request navigationType:(UIWebViewNavigationType)navigationType {
    NSString *method = request.URL.fragment;

        //Don't modify request if we are not on the www.budsies.com or if we already have the header (to avoid infinite loop
        if (![request.URL.host isEqualToString:self.hostName] || [request valueForHTTPHeaderField:@"App-ID"]) 
        {
            return YES;
        }

        [webView loadRequest:[self modifyRequest:request]];

        return NO;
    }

    - (NSURLRequest *)modifyRequest:(NSURLRequest *)request {
    NSMutableURLRequest *newRequest = [request mutableCopy];

        // required header for mobile app
        [newRequest addValue:@"BudsiesMobileIntegrationApp" forHTTPHeaderField:@"App-ID"];

        return [newRequest copy];
    }

## dataURI generation example
    [@"data:image/png;base64," stringByAppendingString:[UIImagePNGRepresentation(self.image) base64EncodedStringWithOptions:NSDataBase64EncodingEndLineWithLineFeed]];

## Calling javascript methods inside the UIWebView
To execute javascript methods on the page use the **stringByEvaluatingJavaScriptFromString** of the UIWebView:

    //set the app name
    NSString *javascript = [NSString stringWithFormat:@"app.views.mobileIntegrationAPI.setAppName('%@')", @"Budsie Demo App"];
    [webView stringByEvaluatingJavaScriptFromString:javascript];

## Handling page events
We use url load interception method to pass events from web page to the native code. It means, that webpage will be redirecting UIWebView to the urls with hashtags, which will be identifying different events. Please intercept them, prevent navigation, and take some actions.

You can intercept such urls via the same delegate method of the UIWebView component: UIWebViewDelegate - (BOOL)webView: shouldStartLoadWithRequest: navigationType:

    - (BOOL)webView:(UIWebView *)webView shouldStartLoadWithRequest:(NSURLRequest *)request navigationType:(UIWebViewNavigationType)navigationType {
        NSString *method = request.URL.fragment;

        // handle events represented via URL
        if ([method isEqualToString:@"getAppName"]) {
            //set the app name
            NSString *javascript = [NSString stringWithFormat:@"app.views.mobileIntegrationAPI.setAppName('%@')", @"Budsie Demo App"];
            [webView stringByEvaluatingJavaScriptFromString:javascript];

            return NO;
         } else if ([method isEqualToString:@"getOrderData"]) {
            if (self.budsieOrderData) {
                // set image and user email, file name need for detect extension if the image
                // the method calls when we come from the app after "intro" page on budsies service (like as init image from the app)
                NSString *javascript = [NSString stringWithFormat:@"app.views.mobileIntegrationAPI.setOrderData('%@', '%@', '%@')", self.budsieOrderData.email, self.budsieOrderData.encodeImageToBase64, self.budsieOrderData.filename];

                [webView stringByEvaluatingJavaScriptFromString:javascript];

                self.budsieOrderData = nil;
            }

            return NO;
        } else if ([method isEqualToString:@"getArtwork"]) {
            // the method for set new image from the app
            SelectImageViewController *imageViewController = [self.storyboard instantiateViewControllerWithIdentifier:@"SelectImageController"];
            imageViewController.delegate = self;

            UINavigationController *navigationController = [[UINavigationController alloc] initWithRootViewController:imageViewController];

            [self presentViewController:navigationController animated:YES completion:nil];

            return NO;
        } else if ([method isEqualToString:@"returnToTheApp"]) {
            [self.navigationController popViewControllerAnimated:YES];

            return NO;
        }

        if (![request.URL.host isEqualToString:self.hostName] || [request valueForHTTPHeaderField:@"App-ID"]) {
            return YES;
        }

        [webView loadRequest:[self modifyRequest:request]];

        return NO;
    }


## Misc 
It's a good practice to show the a loading indicator in the status bar during the long requests.
You can use the following methods of the UIWebViewDelegate to update the loader state:
* (void)webViewDidStartLoad:
* (void)webViewDidFinishLoad:
* (void)webView: didFailLoadWithError