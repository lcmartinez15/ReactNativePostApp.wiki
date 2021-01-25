**EndPoint:** api/projectresources/ProjectCosting

**Controller:** ProjectResourcesController

**Method:** GetProjectCosting(int month, int year)


**Steps**

1. Some validations month and year
2. Defined stard day and end day
3. Get projects info on the service _projectService.GetProjectCostingReport(startDate, endDate);
> get data project of Project table and include data Client, ProjectResources, ProjectResources.Employee, ProjectResources.JobRole



> search employees on bench and add his data like a bench project. AddEmployeesOnBench(List<Project> projects, DateTime startDate, DateTime endDate)
Task<IEnumerable<BenchReportDetailHelper>> GetBenchReportDetail(DateTime startDate, DateTime endDate)
Tables: Employee, benchReportDetail

4. With the complete list of projects check eachone and search on the Project Resources  each employee  and get employeeAttendance
