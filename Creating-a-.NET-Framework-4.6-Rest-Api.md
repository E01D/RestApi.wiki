# Introduction

# Background
## What is REST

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

# Connecting the Api to the Database

Mapping api call to database call.