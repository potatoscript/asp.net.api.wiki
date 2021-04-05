1. Create a new project in visual studio -> select `ASP.NET Web Application (.NET Framework)` -> select `Web API` 

2. DBApi.Models 
```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
namespace DBApi.Models
{
    /// <summary>
    /// Represents one specific project
    /// </summary>
    public class Project
    {
        /// <summary>
        /// ID from SQL
        /// </summary>
        public int Id { get; set; } = 0;
        /// <summary>
        /// project name
        /// </summary>
        public string Name { get; set; } = "";
        /// <summary>
        /// project duedate
        /// </summary>
        public string DueDate { get; set; } = "";
    }
}
```

3. ValuesController.cs
```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Web.Http;
namespace DBApi.Controllers
{
    public class ValuesController : ApiController
    {
        // GET api/values
        public IEnumerable<string> Get()
        {
            return new string[] { "value1", "value2" };
        }
        // GET api/values/5
        public string Get(int id)
        {
            return "value";
        }
        // POST api/values
        public void Post([FromBody]string value)
        {
        }
        // PUT api/values/5
        public void Put(int id, [FromBody]string value)
        {
        }
        // DELETE api/values/5
        public void Delete(int id)
        {
        }
    }
}
```

4. Create a new controller called `ProjectController.cs`
```c#
using DBApi.Models;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Net;
using System.Net.Http;
using System.Web.Http;

namespace DBApi.Controllers
{
    public class ProjectController : ApiController
    {
        List<Project> project = new List<Project>();

        public ProjectController()
        {
            project.Add(new Project { Name = "Project A", DueDate = "20200202", Id = 1 });
            project.Add(new Project { Name = "Project B", DueDate = "20210202", Id = 2 });
            project.Add(new Project { Name = "Project C", DueDate = "20220202", Id = 3 });
        }

        /// <summary>
        /// Gets a list of the of Project Name of all projects.
        /// </summary>
        /// <param name="projectId">The unique identifier for this project</param>
        /// <returns>A list of project name</returns>

        // The way for you to call the custom method
        // a call to the api/Project/GetName for you to call the specify method
        [Route("api/Project/GetName/{projectId:int}")] 
        [HttpGet] // type of call you also can have multiple type like [HttpGet,...]
        public List<string> GetName(int projectId)
        {
            List<string> output = new List<string>();
            foreach(var p in project)
            {
                output.Add(p.Name);
            }
            return output;
        }
        // GET: api/Project
        public List<Project> Get()
        {
            return project;
        }
        // GET: api/Project/5
        public Project Get(int id)
        {
            // FirstOrDefault -> returns the first element of the sequence that satisfies a condition 
            // or a default value if no such element is found
            return project.Where(x => x.Id == id).FirstOrDefault();
        }
        // POST: api/Project
        public void Post(Project val)
        {
            project.Add(val);
        }
        // PUT: api/Project/5
        public void Put(int id, [FromBody]string value)
        {
        }
        // DELETE: api/Project/5
        public void Delete(int id)
        {
        }
    }
}
```






