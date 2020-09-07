1. Add server in Startup.cs:
`services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme).AddCookie();`

2. Add app configuration in Startup.cs:
`app.UseCookiePolicy();`

//add it above app.UseAuthentication(),The order of app configuration is very important.

3. In LoginController.cs,Use System.Security.Claims Class to configure Cookies:

`var claims = new[] { new Claim("UserName", txtuser) };
            var claimsIdentity = new ClaimsIdentity(claims, CookieAuthenticationDefaults.AuthenticationScheme);

            ClaimsPrincipal claimsPrincipal = new ClaimsPrincipal(claimsIdentity);

            Task.Run(async () =>
            {
                await HttpContext.SignInAsync(CookieAuthenticationDefaults.AuthenticationScheme, claimsPrincipal);
            }).Wait();`
4. Get UserName from Cookies:
> In cs: `HttpContext.User.Claims.Where(user => user.Type == "UserName").First().Value`;

> In cshtml: `User.Claims.Where(user => user.Type == "UserName").First().Value`

5. Remove Cookies(Sign Out):

`public IActionResult Index()
        {
            Task.Run(async () =>
            {
                await HttpContext.SignOutAsync();
            }).Wait();`

Reference:[Use cookie authentication without ASP.NET Core Identity](https://docs.microsoft.com/en-nz/aspnet/core/security/authentication/cookie?view=aspnetcore-3.1)