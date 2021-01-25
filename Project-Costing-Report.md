**EndPoint:** api/projectresources/ProjectCosting

**Controller:** ProjectResourcesController

**Method:** GetProjectCosting(int month, int year)


**Steps**

1. Performs Month and Year validations
2. Defines a Start Day and End day
3. Gets the projects information from the service **_projectService.GetProjectCostingReport(startDate, endDate);**
* Gets projects data of Project table and includes data Client, ProjectResources, ProjectResources.Employee, ProjectResources.JobRole

![](https://github.com/lcmartinez15/ReactNativePostApp/blob/master/Blank%20diagram.jpg?raw=true)
* Search employees in bench and add this data as a bench project. 

**AddEmployeesOnBench(List<Project> projects, DateTime startDate, DateTime endDate)**

**Task<IEnumerable<BenchReportDetailHelper>> GetBenchReportDetail(DateTime startDate, DateTime endDate)**
Tables: Employee, benchReportDetail

4. With the complete list of projects, it checks each one and searches each employee on the Project Resources table  and gets employeeAttendance