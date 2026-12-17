# Employee attendance · Windows Forms

This desktop application covers employee registration, barcode scanning and attendance reporting. The historical repository name differs from the implementation here.

| Workflow | Entry point |
| --- | --- |
| Registration | [Registration.cs](Registration.cs) |
| Scanning | [Scanning.cs](Scanning.cs) |
| Reports | [Reporting.cs](Reporting.cs) |

## Development environment

The legacy solution targets .NET Framework 4.5 on Windows. Review the project reference paths before building. Scanning depends on camera support and barcode libraries. The project directly references iTextSharp binaries in bin/Debug, so those dependencies are retained. Use test records only.

See the separate [AngularJS forms example](https://github.com/spabba1/EmployeeAttendanceModule) for browser-based data binding.
