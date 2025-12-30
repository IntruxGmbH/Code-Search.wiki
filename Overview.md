This ServiceNow Scoped Application offers a system wide code search.

All features listed below integrated into the existing out-of-the-box Code Search (Classic/ServiceNow Studio) without any setup.

| Feature / Capability             | ServiceNow Code Search | Intrux Code Search |
|----------------------------------|------------------------|--------------------|
| Support for asynchronous search  | ❌ No                   | ✅ Yes             |
| Classic Studio Support           | ❌ Limited              | ⚠️ Workaround provided |
| Flows                            | ❌ No                   | ✅ Yes             |
| Flow Actions                     | ❌ No                   | ✅ Yes             |
| Workflows (legacy)               | ❌ No                   | ✅ Yes             |
| Forms (Fields, Annotations, ...) | ❌ No                   | ✅ Yes             |
| Tables without `sys_class_name`  | ❌ No                   | ✅ Yes             |
| New tables (e.g. UI Builder)     | ❌ No                   | ✅ Yes             |

# Features
## Async Search
<img width="983" height="410" alt="image" src="https://github.com/user-attachments/assets/15af3221-c382-497a-b0f0-a891b2d03e89" />

Options:
- Search Group (sn_codesearch_search_group) (Optional)
 A Search Group is preconfigured set of tables. With Intrux Code Search installed, all configuration tables will be searched so just select any if you want to do a normal code search

- Search Table (Optional)
 If a Search Group is selected, you can select table of the the group. If no Search Group is selected, you can search any table in the system (e.g. Task).

- Search Extensions (Only available if Search Group is empty)
 All table extensions will be searched, e.g. if Task is selected for table, Incident, Incident Task, Change Request, etc. will also be searched.

- Scope (Optional)
 Search only in the provided Scope (if the currently searched table has a "Application" (sys_scope) field)

Result:

<img width="867" height="362" alt="image" src="https://github.com/user-attachments/assets/d3f4290d-6031-4738-a0b6-a592117a287f" />

## Classic Studio Support
The Classic Studio has a fixed set of tables for which search results will be displayed - regardless of which tables you add to the Studio Search Group.

The Intrux Code Search Application comes with a optional fix for this though:
/nav_to.do?uri=sys_client_extension_point.do?sys_id=e4a25540c3ed7690de14d8477d0131cb
<img width="820" height="230" alt="image" src="https://github.com/user-attachments/assets/43c755b8-9800-4a5b-92d2-0eafcb70e619" />

By following the instruction (global UI Script fixing the underlying bug), you will allow for all results to be shown in the Classic Studio.

Note: For the fix to take affect, you *must* open a single form or list once - otherwise the global UI Script will not load.


## Flows
Example Flow

<img width="639" height="626" alt="image" src="https://github.com/user-attachments/assets/db56001c-527f-42ec-8a51-59b6d41daf9a" />

If searched for "code_search" it will be now found by the Studio Search

<img width="1272" height="708" alt="image" src="https://github.com/user-attachments/assets/8497578a-a395-4db0-88b3-f0246c36d8a1" />

Flow Designer artifacts are effectively stored as embedded attachments and cannot be directly searched. The Intrux Code Search Application converts them to JSON, caches them and forwards the code search to the cached JSON values.

## Flow Actions
In the same manner as Flows are searched, Flow Actions are also searchable

<img width="1291" height="490" alt="image" src="https://github.com/user-attachments/assets/9bf9406c-a2d7-41b9-8559-966a8a1638ef" />

## Workflow
Same for legacy workflows

<img width="732" height="737" alt="image" src="https://github.com/user-attachments/assets/9da9e42e-fd0d-44bd-b13f-8f3b6eee4808" />

Result

<img width="1211" height="596" alt="image" src="https://github.com/user-attachments/assets/8a71b0c5-b0ba-4b9c-951d-7b62b5b97436" />

## Forms
Without the Intrux Code Search app, you will not be able to use the OOTB code .Annotations are XML'ed when saving a form, so they are contained in Update XMLs / Update Sets, but they are not stored in any metadata file, so they cannot be searched 

## Tables without `sys_class_name`
The OOTB Code Search has a bug, where it won't search tables that do not have a sys_class_name field. A ticket we opened for this was closed with "won't fix", so we added a workaround in this app so those tables will still be searched. This way, you the sys_trigger table will be searched - which some groups are configured with out-of-the-box.

## New tables
The Intrux Code Search App treats all tables part of a Search Group as overrides to the default *search ever application file* and as such, if a new table (e.g. the UI Builder tables) are added, they will be automatically searched (because no dedicated search table configuration exists).

Example (Cloned Page Variant for Post Incident Report with custom condition and a modified event handler):

<img width="983" height="634" alt="image" src="https://github.com/user-attachments/assets/8c2a9b83-86ba-4dc1-9160-3749b4cb2d53" />


Result

<img width="744" height="285" alt="image" src="https://github.com/user-attachments/assets/fce7ea80-11fb-42ac-9681-cd22afab7e85" />


