# Introduction

# Background

## Before REST there was SOAP



Soap offers the following benefits:
* WS-Security
* WS-AtomicTransaction
* WS-ReliableMessaging

Problems with Soap:
Brittle

It is really easy to break an exposed interface due to SOAP relies on strong typing.  Just changing a parameter from a integer 64 to an integer 32 will cause a client to no longer be able to communicate to the server.  Another way of thinking of it, imagine if you asked  a waitress for a 64 ounce coke, and all she could bring you was a 32 ounce.  Would you turn the coke down?  Most likely you would not and just adapt and order a refill.  If you were constrained by the same rules that SOAP is constrained by, most likely you would be thirsty till you could track down a larger glass.  

All of the strong typing is just not needed in distributed systems.  Instead let the client read the information and have it figure out how it needs to store and represent it.  

And this leads to the  most important point: speed of change.  There rarely is an IT executive who does not ask if the work can be done by today, or possibly tomorrow.  THey j
At the end of the day, the goal is to communicate information between two computers.  SOAP 

## What is REST

REST stands for **Re**presentational **S**tate **T**ransfer.


# Creating the Visual Studio Solution

Create a Visual Studio Project

![Create a new ASP.NET project](https://github.com/E01D/RestApi/blob/master/wiki/images/AspNetcoreWebApplication.png)

Choose the version of the framework you want.

![Choose the framework version](https://github.com/E01D/RestApi/blob/master/wiki/images/AspNetcoreWebApplication-2.png)

For this how-to, we are going to create a solution that targets the 4.6 Framework.  We will be creating another version of this tutorial for .NET Core 2.0 after this article is complete.

Creating a basic Api



```chsarp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;

namespace DemoProject.Controllers
{
    [Route("api/[controller]")]
    public class ValuesController : Controller
    {
        // GET api/values
        [HttpGet]
        public IEnumerable<string> Get()
        {
            return new string[] { "value1", "value2" };
        }

        // GET api/values/5
        [HttpGet("{id}")]
        public string Get(int id)
        {
            return "value";
        }

        // POST api/values
        [HttpPost]
        public void Post([FromBody]string value)
        {
        }

        // PUT api/values/5
        [HttpPut("{id}")]
        public void Put(int id, [FromBody]string value)
        {
        }

        // DELETE api/values/5
        [HttpDelete("{id}")]
        public void Delete(int id)
        {
        }
    }
}

```

When a .NET api proejct

Simplying the REST Web Architecture

Up to this point, we have created the following web pages.  

Is this many web pages really needed as a lot of the code appears to be the same.

# Utilizing a Command Pattern

# Settings
```chsarp
XSettings.Connect(connectionString);
XSettings.Set("Key", "Value");
XSettings.Get("Key", "Value");

```

# Identifiers
Almost all objects that exist in a database have identifers assigned to them, but the identifiers are usually only unique per table when they are numeric.  

```chsarp
XIdentification.Initialize(); // should connect using XSettings and get last identifier issued.
```
# Connecting the Api to the Database

## Setting up Migrations

Mapping api call to database call.