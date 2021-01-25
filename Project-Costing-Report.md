## Project Costing Report


EndPoint: api/projectresources/ProjectCosting?include=employeerelationships&month=1&year=2021

Controller: ProjectResourcesController
Method: GetProjectCosting(int month, int year)

Steps
1- Some validations month and year
2- Defined stard day and end day
3- _projectService.GetProjectCostingReport(startDate, endDate);
get data project of Project table and include data Client, ProjectResources, ProjectResources.Employee, ProjectResources.JobRole



serach employees on bench and add his data like a bench project

AddEmployeesOnBench(List<Project> projects, DateTime startDate, DateTime endDate)
Task<IEnumerable<BenchReportDetailHelper>> GetBenchReportDetail(DateTime startDate, DateTime endDate)
Tables: Employee, benchReportDetail

With the complete list of projects check eachone and search on the Project Resources  each employee  and get employeeAttendance
