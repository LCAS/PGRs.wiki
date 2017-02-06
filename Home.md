# The new PGR management system for the College of Science, University of Lincoln

A [prototype of a PGR management](https://github.com/jamie-lord/PGRs) system had been implemented by CompSci student [Jamie Lord](https://github.com/jamie-lord). While this has been shown as working in principle, it is not yet fit for purpose for a deployment to the college level. The current prototype is available at http://pgr.network.uni/.


## Aims & Objectives

The aim of this project is to "support and facilitate a more efficient and effective management of PGR students in the College of Science, aligned with the ['Postgraduate – Research Regulations'](http://secretariat.blogs.lincoln.ac.uk/university-regulations/)"

### Objectives

1. **Requirement Analysis:** A focus group (2-3 experienced PGR students, selected PGR administrators from schools in the college of science, the CRDB chair, and the CRDB Administrator) will be interviewed to complete and prioritise the list of issues and features to be addressed
1. **Supporting PGR Students:** Students will use the system as
  1. a one-stop-shop to submit forms and access and modify personal data
  1. guided support to the PGR journey, in terms of deadlines
  1. an archive and searchable repository of supervision records and submitted forms to guide the research
  1. system to submit the forms
1. **Supporting Supervisors:** Supervisors will be able to use the system to
  1. see the upcoming deadlines for all their supervised students
  1. store and review past forms 
  1. notifications (email) of upcoming deadlines for students
  1. submit forms in accordance with the [Postgraduate – Research Regulations](http://secretariat.blogs.lincoln.ac.uk/university-regulations/)
1. **Supporting (School) PGR Administrators:** Administrators will be provided with
  1. a dashboard with upcoming deadlines for form submission for all PGR students of their school
  1. a status system for forms, indicating forms due, submitted, revised, and accepted.
  1. an interface to manage students' details
  1. reports for student population and individual students
1. **Supporting CRDB and school progression panels** by means of functionality to
  1. generate reports for student population and individual students
  1. revisit past decision and take more informed choices
  1. directly document and communicate decisions (and recommendations) back to supervisor and PGR students
1. **Supporting the College/University** via
  1. providing a full (dated) trail of communication and forms submitted by students for visa procedures
  1. offering statistical analyses regarding delays and PGR journey progress to inform regulation revision and general reporting

Secondary (and non-funcitonal) objectives

1. openness to potentially allow rollout to the whole institution
1. flexibility to facilitate changes in regulations (in terms of timeline, forms, approval procedures)
1. clearly structured user and role management, utilising university SSO to ease login procedures and role assignment.

## Implementation Options

The following options are considered

1. Improve the existing prototype (based on [PHP lavarel](https://laravel.com/) and [MySQL](https://www.mysql.com/):
  * Pros: Existing prototype that has been shown to be working for many use cases already, simple deployment and tailored interface for the different user groups. Ease of integration with regulatory workflows and intuitive UI, relatively cheap with experienced developers available and application framework existing.
  * Cons: Extra work to be done to integrate with university systems (single sign-on, document repository)
1. Implement a SharePoint app
  * Pros: good integration with central university system, unified login
  * Cons: cumbersome UI, lack of flexibility to provide active support in workflows, lack of experienced developers (longer development time, expensive)
1. Blackboard
  * Pros: Existing technology, cheap
  * Cons: extremely inefficient to implement procedures and support workflows, Unintuitive UI, no flexibility and guidance through regulatory processes

It is recommended to use the existing prototype and develop it further, option 1.

## Specific features requests and initial requirements identified by College of Science PGR Administrators

The following features have been identified as priorities to be implemented for a College of Science PGR Management system from an ad-hoc, unstructured interview process (with Nichola Smith and Jane Chapman).

* Support different programmes, not only CS
* Clear identification of director of study (not just 1 & 2)
* We need to replace GSX by some new identifiers, Jane to suggest a list with IDs
* Remove D.o.B. and address (should eventually be removed from system, for now just don’t enter)
* Tier 4 status needs to be represented (including the visa finishing date, UKBA status extended)
* Nice to have features:
* Include the monthly seminar meetings attendance
* GS4s
* On interruption, move all events further into the future
* “Time until start” looks inconsistent, missed deadline don’t show, should show in red or something
* Check: Move timeline in student view with mouse
* Enable reports for staff admins
* Show only active students (more filters)

A number of derived and more detailed [Current Issues](/LCAS/PGRs/issues) have been and will further be identified to make this software fit for purpose.


