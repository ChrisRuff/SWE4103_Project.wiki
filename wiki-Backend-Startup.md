Contained within the namespace 'backend', this will set up and configure the projects runtime environment  
# Functions  
### public Startup(IConfiguration configuration)  
**Input**: desired configurations in the form of IConfiguration    
**Output**: N/A  
Sets the current program configurations to those specified by the function input  
### public void ConfigureServices(IServiceCollection services)  
**Input**: desired services in the form of IServiceCollection  
**Output**: N/A  
Called by the runtime, this adds services to the programs container.  Configures a path for static react files for which to be served on production  
### public void Configure(IApplicationBuilder app, IWebHostEnvironment env)  
**Input**:  
1. desired app specs in the form IApplicatonBuilder  
2. desired web environment in the form IWebHostEnvironment  

**Output**: N/A  
Being called at runtime, it configures the HTTP request pipeline, and using the react development server to configure the runtime environment

