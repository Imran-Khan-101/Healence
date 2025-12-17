{
  "[TENANT_ID]": "[EMR_SAAS_TENANT]",
  "base_url": "https://[clinic-subdomain].emr-saas.com",
  "knowledge": {
    "version": "1.3",
    "updated_at": "2025-10-09",
    "context": "EMR SaaS — Settings. Purpose: let the LLM guide users on WHERE to perform actions, WHY something does/doesn't appear, and WHAT fields exist.",
    "navigation": {
      "organization": {
        "label": "Organization",
        "url": "/settings/organization"
      },
      "locations": {
        "label": "Locations",
        "url": "/settings/locations"
      },
      "practitioners_tabs": {
        "list": {
          "label": "Practitioners",
          "url": "/settings/practitioners/list"
        },
        "invitations": {
          "label": "Invitations",
          "url": "/settings/practitioners/invitations"
        }
      },
      "services": {
        "label": "Services",
        "url": "/settings/services"
      },
      "integrations": {
        "label": "Integrations",
        "url": "/settings/integrations"
      }
    },
    "high_level_rules": [
      "Settings uses different URLs per submenu but stays in the same page shell.",
      "Clinic can add a practitioner once; after creation, the clinic cannot edit Basic Info or Professional Details for that practitioner.",
      "Clinic admins CAN edit: (a) practitioner-to-location assignment (and practitioner hours within those locations) and (b) practitioner pricing per service (offer toggle + fee).",
      "Services are managed at Settings → Services; practitioner-specific pricing overrides the service default price for that clinic.",
      "Locations are managed at Settings → Locations.",
      "Organization-level branding, time/locale, compliance, and appointment defaults are under Settings → Organization."
    ],
    "where_to_do_what": [
      {
        "action": "Add a new location",
        "where": "Settings → Locations",
        "url": "/settings/locations",
        "notes": "Use 'Add New Location'; then attach practitioners."
      },
      {
        "action": "Edit a location (hours, contact, address)",
        "where": "Settings → Locations → open a location",
        "url": "/settings/locations"
      },
      {
        "action": "Attach/remove practitioner from a location",
        "where": "Settings → Locations → open a location → Attach Practitioners",
        "url": "/settings/locations",
        "notes": "You can also set practitioner hours per location."
      },
      {
        "action": "Add a practitioner (one-time per practitioner)",
        "where": "Settings → Practitioners → Practitioners tab → Add Practitioner",
        "url": "/settings/practitioners/list",
        "notes": "Lookup supports first_name, last_name, optional license_number; if not found, fill Basic Info & Professional Details."
      },
      {
        "action": "Set practitioner hours per location",
        "where": "Settings → Locations → open a location (or from practitioner → Locations tab)",
        "url": "/settings/locations",
        "notes": "Hours must fit inside the location's operating hours."
      },
      {
        "action": "Set practitioner pricing per service",
        "where": "Settings → Practitioners → open practitioner → Pricing",
        "url": "/settings/practitioners/list",
        "notes": "Toggle offer_service and set fee. Fee overrides service default price for this clinic."
      },
      {
        "action": "Invite / resend invite to practitioner",
        "where": "Settings → Practitioners → Invitations",
        "url": "/settings/practitioners/invitations"
      },
      {
        "action": "Manage services (add/edit/archive)",
        "where": "Settings → Services",
        "url": "/settings/services"
      },
      {
        "action": "Branding (logo/theme/colors/font)",
        "where": "Settings → Organization → Appearance",
        "url": "/settings/organization"
      },
      {
        "action": "Time zone / locale / formats",
        "where": "Settings → Organization → Time & Locale",
        "url": "/settings/organization"
      },
      {
        "action": "Compliance & business identifiers",
        "where": "Settings → Organization → Business & Compliance",
        "url": "/settings/organization"
      },
      {
        "action": "Appointment defaults",
        "where": "Settings → Organization → Appointment Settings",
        "url": "/settings/organization"
      }
    ],
    "dependencies": [
      {
        "goal": "Attach a practitioner to a location",
        "requires": [
          "Practitioner exists",
          "Location exists"
        ],
        "how_to_create_missing": [
          {
            "if_missing": "Practitioner",
            "do": "Add at /settings/practitioners/list (lookup by first_name, last_name, optional license_number; then invite/activate if applicable)"
          },
          {
            "if_missing": "Location",
            "do": "Create at /settings/locations"
          }
        ]
      },
      {
        "goal": "Set practitioner-specific pricing",
        "requires": [
          "Practitioner exists",
          "Service exists"
        ],
        "how_to_create_missing": [
          {
            "if_missing": "Service",
            "do": "Create at /settings/services"
          },
          {
            "then": "Open practitioner → Pricing at /settings/practitioners/list to set offer toggles and fees"
          }
        ]
      },
      {
        "goal": "Set practitioner hours at a location",
        "requires": [
          "Location operating hours defined",
          "Practitioner assigned to that location"
        ],
        "how_to_create_missing": [
          {
            "if_missing": "Location hours",
            "do": "Define in the location's detail at /settings/locations"
          },
          {
            "if_missing": "Assignment",
            "do": "Attach practitioner to the location first at /settings/locations"
          }
        ]
      }
    ],
    "permissions_and_editability": [
      {
        "entity": "Practitioner",
        "create": "Clinic can add practitioner once via Settings → Practitioners.",
        "edit": {
          "clinic": "After creation, clinic cannot edit Basic Info or Professional Details. Clinic CAN edit (a) locations assignment and practitioner hours per assigned location, (b) pricing per service (offer toggle + fee).",
          "system_admin": "May edit identity/licensure per global policy (implementation-specific)."
        }
      },
      {
        "entity": "Location",
        "create_edit": "Clinic can create/edit location data and operating hours; can attach/detach practitioners and set practitioner hours for that location."
      },
      {
        "entity": "Service",
        "create_edit": "Managed in Settings → Services (name/category/description/delivery mode/default price/status). Clinic sets practitioner-specific overrides via practitioner → Pricing."
      }
    ],
    "troubleshooting": [
      {
        "symptom": "Practitioners not showing in Locations when attaching.",
        "explanations": [
          "No practitioners exist yet for this clinic.",
          "Invitation pending / practitioner not active (if workflow requires activation).",
          "Search/filter mismatch or wrong clinic context."
        ],
        "fix": [
          "Add practitioners at /settings/practitioners/list (use lookup: first_name, last_name, optional license_number).",
          "Activate/accept invitations at /settings/practitioners/invitations.",
          "Clear filters and ensure correct clinic context."
        ],
        "where_to_fix": [
          "/settings/practitioners/list",
          "/settings/practitioners/invitations",
          "/settings/locations"
        ]
      },
      {
        "symptom": "Cannot edit practitioner name, email, license, or professional profile.",
        "explanations": [
          "By design, clinic cannot edit Basic Info or Professional Details after creation."
        ],
        "fix": [
          "Edit only locations assignment, practitioner hours, and pricing per service.",
          "Escalate to system admin for identity/licensure updates if policy allows."
        ],
        "where_to_fix": [
          "/settings/practitioners/list",
          "/settings/locations"
        ]
      },
      {
        "symptom": "Practitioner pricing screen shows no services.",
        "explanations": [
          "No services exist yet.",
          "Service is inactive/archived.",
          "Practitioner not assigned to any location (some UIs hide pricing if unassigned)."
        ],
        "fix": [
          "Create/activate services at /settings/services.",
          "Assign practitioner to at least one location at /settings/locations.",
          "Then set offer toggles and fees under practitioner → Pricing."
        ],
        "where_to_fix": [
          "/settings/services",
          "/settings/locations",
          "/settings/practitioners/list"
        ]
      },
      {
        "symptom": "Cannot set practitioner hours for a location.",
        "explanations": [
          "Location operating hours not defined.",
          "Practitioner not yet attached to that location."
        ],
        "fix": [
          "Define location operating hours in /settings/locations.",
          "Attach the practitioner to the location, then set practitioner-specific hours."
        ],
        "where_to_fix": [
          "/settings/locations"
        ]
      },
      {
        "symptom": "Service visible but not selectable for booking with this practitioner.",
        "explanations": [
          "Offer toggle is OFF for that practitioner.",
          "Service inactive/archived.",
          "Delivery mode conflicts with clinic/practitioner availability rules."
        ],
        "fix": [
          "Turn ON 'offer service' in practitioner → Pricing.",
          "Activate/edit the service at /settings/services.",
          "Align delivery mode and availability settings."
        ],
        "where_to_fix": [
          "/settings/practitioners/list",
          "/settings/services"
        ]
      }
    ],
    "faq_examples": [
      {
        "q": "Where can I add a new location?",
        "a": "Settings → Locations (/settings/locations) → 'Add New Location'."
      },
      {
        "q": "How do I attach a practitioner to a location?",
        "a": "Open the location at /settings/locations → 'Attach Practitioners' → Save. Set practitioner hours if needed."
      },
      {
        "q": "Why aren't practitioners appearing when I try to attach them to a location?",
        "a": "Add/activate practitioners first in Settings → Practitioners, or clear filters. Then attach from Locations."
      },
      {
        "q": "How do I set which services a practitioner offers and their fees?",
        "a": "Settings → Practitioners (/settings/practitioners/list) → open the practitioner → Pricing tab. Toggle 'offer service' and set fee."
      },
      {
        "q": "Why can't I edit a practitioner's basic or professional details?",
        "a": "Clinics can only edit locations assignment, practitioner hours, and pricing after creation. Basic/Professional details are locked by design."
      },
      {
        "q": "Where do I add or edit services?",
        "a": "Settings → Services (/settings/services). Practitioner-level overrides live under practitioner → Pricing."
      },
      {
        "q": "How do I change logo or theme?",
        "a": "Settings → Organization (/settings/organization) → Appearance tab."
      },
      {
        "q": "How do I set time zone or date/time format?",
        "a": "Settings → Organization → Time & Locale tab."
      },
      {
        "q": "Where do I enter tax/registration/license info for the clinic?",
        "a": "Settings → Organization → Business & Compliance tab."
      },
      {
        "q": "How do I change default session duration or booking windows?",
        "a": "Settings → Organization → Appointment Settings tab."
      }
    ],
    "routing_aliases": [
      {
        "alias": "public portal",
        "maps_to": "/settings/locations|/settings/services|/settings/practitioners/list (depends on task)"
      },
      {
        "alias": "public website",
        "maps_to": "/settings/locations|/settings/services|/settings/practitioners/list"
      },
      {
        "alias": "add doctor",
        "maps_to": "/settings/practitioners/list"
      },
      {
        "alias": "invite practitioner",
        "maps_to": "/settings/practitioners/invitations"
      },
      {
        "alias": "manage services",
        "maps_to": "/settings/services"
      },
      {
        "alias": "manage locations",
        "maps_to": "/settings/locations"
      }
    ],
    "knowledge": {
      "/": {
        "page_title": "Tenant Home Redirect",
        "module": "Core",
        "description": "Redirects to tenant login or appropriate landing based on auth. Access: Public; authenticated users are redirected by role to dashboards. Workflow: detect session → resolve role → route to practitioner or patient dashboard. Source: routes/tenant.php (home).",
        "key_data_fields": [
          {
            "field_name": "redirect_target",
            "purpose": "Computed destination path based on role",
            "edit_constraints": "System computed; read-only."
          }
        ],
        "user_actions": [
          "Navigate to Login"
        ]
      },
      "/login": {
        "page_title": "Tenant Login Redirect",
        "module": "Authentication",
        "description": "Redirects users to central login to begin secure SSO. Access: Public. Workflow: tenant → central SSO → back to tenant /sso/start. Source: routes/tenant.php (/login).",
        "key_data_fields": [
          {
            "field_name": "central_login_url",
            "purpose": "Computed central login URL with return path",
            "edit_constraints": "System generated; read-only."
          }
        ],
        "user_actions": [
          "Proceed to Central Login"
        ]
      },
      "/sso/start": {
        "page_title": "SSO Start (Tenant)",
        "module": "Authentication",
        "description": "Receives one-time SSO code and establishes tenant session after secure server-to-server exchange. Access: Public (code-bound). Workflow: validate code → exchange in central → create/update tenant user → assign role (Patient if linked) → login → redirect. Source: routes/tenant.php (/sso/start).",
        "key_data_fields": [
          {
            "field_name": "code",
            "purpose": "Opaque one-time code for SSO exchange",
            "edit_constraints": "Single-use; expires; read-only from URL"
          },
          {
            "field_name": "redirect_internal",
            "purpose": "Post-auth tenant path",
            "edit_constraints": "Computed at central; read-only."
          }
        ],
        "user_actions": [
          "Establish Session",
          "Redirect to Dashboard"
        ]
      },
      "/logout": {
        "page_title": "Global Logout",
        "module": "Authentication",
        "description": "Terminates tenant session (and optionally public portal), then redirects to central login. Access: Authenticated. Workflow: perform global logout service → invalidate session → compute redirect (central or public portal). Source: routes/tenant.php (logout).",
        "key_data_fields": [
          {
            "field_name": "from_public_portal",
            "purpose": "Signals public portal flow",
            "edit_constraints": "Query param; read-only at runtime."
          }
        ],
        "user_actions": [
          "Logout"
        ]
      },
      "/dashboard": {
        "page_title": "Tenant Dashboard",
        "module": "Core",
        "description": "Role-aware landing. Access: Authenticated. Workflow: if Patient → patient dashboard; if Practitioner → practitioner dashboard; else render tenant dashboard. Source: routes/tenant.php (dashboard).",
        "key_data_fields": [
          {
            "field_name": "auth.user.roles",
            "purpose": "Determines landing destination and visible widgets",
            "edit_constraints": "Managed by RBAC; read-only to UI."
          }
        ],
        "user_actions": [
          "Navigate to Role Dashboard"
        ]
      },
      "/patient-dashboard": {
        "page_title": "Patient Dashboard",
        "module": "Patient Portal",
        "description": "Shows patient-specific tiles and summaries. Access: Authenticated Patient. Workflow: resolve patient in central by email → load tenant appointments and tiles. Source: routes/tenant.php (patient-dashboard), Tenant\\PatientDashboardController@index.",
        "key_data_fields": [
          {
            "field_name": "appointments_summary",
            "purpose": "Upcoming/Recent appointments",
            "edit_constraints": "Read-only aggregation."
          }
        ],
        "user_actions": [
          "View Appointments",
          "Manage Health History"
        ]
      },
      "/practitioner-dashboard": {
        "page_title": "Practitioner Dashboard",
        "module": "Clinical",
        "description": "Practitioner landing with schedule and tasks. Access: Role 'Practitioner'. Workflow: load practitioner context from central → render schedules, tasks. Source: routes/tenant.php (practitioner-dashboard), Tenant\\PractitionerDashboardController@index.",
        "key_data_fields": [
          {
            "field_name": "today_schedule",
            "purpose": "List of today's sessions",
            "edit_constraints": "Read-only aggregation."
          }
        ],
        "user_actions": [
          "Open Session",
          "Review Tasks"
        ]
      },
      "/attendance/status": {
        "page_title": "Attendance Status",
        "module": "Workforce",
        "description": "Returns current user's clock state and last events. Access: Authenticated. Workflow: query attendance state. Source: routes/tenant.php (attendance group), Tenant\\AttendanceController@getStatus.",
        "key_data_fields": [
          {
            "field_name": "status",
            "purpose": "IN/OUT state",
            "edit_constraints": "Computed; read-only."
          },
          {
            "field_name": "last_clock_in",
            "purpose": "Timestamp of last IN",
            "edit_constraints": "System-managed; read-only."
          },
          {
            "field_name": "last_clock_out",
            "purpose": "Timestamp of last OUT",
            "edit_constraints": "System-managed; read-only."
          }
        ],
        "user_actions": [
          "View Status"
        ]
      },
      "/attendance/clock-in": {
        "page_title": "Clock In",
        "module": "Workforce",
        "description": "Creates a clock-in entry. Access: Authenticated staff. Workflow: validate state → insert attendance record. Source: Tenant\\AttendanceController@clockIn.",
        "key_data_fields": [
          {
            "field_name": "timestamp",
            "purpose": "Clock-in time",
            "edit_constraints": "Server time; read-only to end-user."
          },
          {
            "field_name": "location",
            "purpose": "Optional point of service",
            "edit_constraints": "Editable by user; validated by controller if present."
          }
        ],
        "user_actions": [
          "Clock In"
        ]
      },
      "/attendance/clock-out": {
        "page_title": "Clock Out",
        "module": "Workforce",
        "description": "Creates a clock-out entry. Access: Authenticated staff. Workflow: validate matching IN → write OUT. Source: Tenant\\AttendanceController@clockOut.",
        "key_data_fields": [
          {
            "field_name": "timestamp",
            "purpose": "Clock-out time",
            "edit_constraints": "Server time; read-only to end-user."
          }
        ],
        "user_actions": [
          "Clock Out"
        ]
      },
      "/activity-logs": {
        "page_title": "Activity Logs",
        "module": "Audit",
        "description": "Lists tenant activity logs. Access: Authenticated (often Admin). Workflow: paginate activitylog entries. Source: ActivityLogController@index.",
        "key_data_fields": [
          {
            "field_name": "filters",
            "purpose": "Filter by actor/date/module",
            "edit_constraints": "Editable by Admin; filters only."
          }
        ],
        "user_actions": [
          "Review Logs"
        ]
      },
      "/calendar": {
        "page_title": "Calendar",
        "module": "Scheduling",
        "description": "Role-aware calendar. Access: Authenticated. Workflow: If Patient, load their appointments; else route to CalendarController@index. Source: routes/tenant.php (/calendar).",
        "key_data_fields": [
          {
            "field_name": "appointments[]",
            "purpose": "Events for the view",
            "edit_constraints": "Read-only aggregation."
          }
        ],
        "user_actions": [
          "Browse Calendar"
        ]
      },
      "/appointments": {
        "page_title": "Appointments Index",
        "module": "Scheduling",
        "description": "Shows appointment list/grid with filters. Access: Authenticated; typically Scheduler/Admin. Workflow: load filters → fetch data via Tenant\\AppointmentController@index. Source: routes/tenant.php (appointments group).",
        "key_data_fields": [
          {
            "field_name": "practitioner",
            "purpose": "Filter by provider",
            "edit_constraints": "Editable by Scheduler/Admin."
          },
          {
            "field_name": "location",
            "purpose": "Filter by clinic site",
            "edit_constraints": "Editable by Scheduler/Admin."
          },
          {
            "field_name": "service",
            "purpose": "Filter by service type",
            "edit_constraints": "Editable by Scheduler/Admin."
          },
          {
            "field_name": "date_range",
            "purpose": "Filter by window",
            "edit_constraints": "Editable by Scheduler/Admin."
          }
        ],
        "user_actions": [
          "Browse Appointments",
          "Open Create"
        ]
      },
      "/appointments/create": {
        "page_title": "Create Appointment",
        "module": "Scheduling",
        "description": "Create an appointment. Access: Scheduler, Admin. Workflow: search/link patient → select service/location → calculate availability → store appointment (Tenant\\AppointmentController@store).",
        "key_data_fields": [
          {
            "field_name": "patient",
            "purpose": "Patient to link",
            "edit_constraints": "Editable by 'Scheduler' and 'Admin' until appointment completed."
          },
          {
            "field_name": "service",
            "purpose": "Determines default duration and type",
            "edit_constraints": {
              "roles": [
                "Scheduler",
                "Admin"
              ],
              "when": "Editable until status is 'completed'"
            }
          },
          {
            "field_name": "location",
            "purpose": "Clinic site",
            "edit_constraints": "Editable by 'Scheduler' if provider supports location."
          },
          {
            "field_name": "datetime",
            "purpose": "Scheduled start",
            "edit_constraints": "Editable by 'Scheduler'/'Admin' if status in ['pending','confirmed']."
          },
          {
            "field_name": "mode",
            "purpose": "In-person or virtual",
            "edit_constraints": "Editable before session start; read-only after."
          }
        ],
        "user_actions": [
          "Search Patients",
          "Link Patient",
          "Check Availability",
          "Save Appointment"
        ]
      },
      "/appointments/[appointment_id]/manage-appointment": {
        "page_title": "Manage Appointment",
        "module": "Scheduling",
        "description": "Modify appointment details with audit. Access: Scheduler, Admin; Practitioners may edit notes only. Workflow: validate status rules → apply changes → log activity. Source: Tenant\\AppointmentController@updateManageAppointment.",
        "key_data_fields": [
          {
            "field_name": "service",
            "purpose": "Change visit type",
            "edit_constraints": "Editable by 'Scheduler'/'Admin' if status != 'completed'."
          },
          {
            "field_name": "location",
            "purpose": "Update clinic site",
            "edit_constraints": "Editable by 'Scheduler'/'Admin' if provider supports location."
          },
          {
            "field_name": "datetime",
            "purpose": "Reschedule time",
            "edit_constraints": "Editable by 'Scheduler' if > 1 hour before start; 'Admin' anytime."
          },
          {
            "field_name": "notes",
            "purpose": "Operational notes",
            "edit_constraints": "Editable by 'Scheduler','Admin', and assigned 'Practitioner' until completed."
          }
        ],
        "user_actions": [
          "Edit Appointment",
          "Save Changes"
        ]
      },
      "/appointments/[appointment_id]/status": {
        "page_title": "Update Appointment Status",
        "module": "Scheduling",
        "description": "Transition appointment status. Access: Scheduler, Admin. Workflow: validate allowed transitions (e.g., pending ⇄ confirmed; cannot modify after completed) → persist. Source: Tenant\\AppointmentController@updateStatus.",
        "key_data_fields": [
          {
            "field_name": "status",
            "purpose": "Lifecycle state",
            "edit_constraints": "Editable by Scheduler/Admin only while not 'completed'."
          }
        ],
        "user_actions": [
          "Update Status"
        ]
      },
      "/appointments/[appointment_id]/session": {
        "page_title": "Session Details",
        "module": "Clinical",
        "description": "Encounter context for an appointment. Access: Assigned Practitioner; enforced by pivot check. Workflow: verify practitioner assignment → load patient (central) and encounter → render session. Source: routes/tenant.php (current-session).",
        "key_data_fields": [
          {
            "field_name": "appointment",
            "purpose": "Encounter anchor",
            "edit_constraints": "Read-only context."
          },
          {
            "field_name": "encounter",
            "purpose": "Clinical notes and vitals",
            "edit_constraints": "Editable by assigned Practitioner while session active."
          }
        ],
        "user_actions": [
          "Start Session",
          "Capture Notes"
        ]
      },
      "/appointments/[appointment_id]/ai-summary": {
        "page_title": "AI Summary",
        "module": "Clinical AI",
        "description": "Displays AI-generated summary for the appointment context. Access: Practitioner/Admin. Workflow: assemble patient context → call BedrockAIService → render. Source: Tenant\\AppointmentController@showAISummary, Tenant\\AISummaryController.",
        "key_data_fields": [
          {
            "field_name": "patient_context",
            "purpose": "Aggregated medical history for LLM",
            "edit_constraints": "System generated; read-only."
          }
        ],
        "user_actions": [
          "View Summary",
          "Send to Patient"
        ]
      },
      "/ai-summary/generate": {
        "page_title": "Generate AI Summary",
        "module": "Clinical AI",
        "description": "Generates AI summary with robust fallbacks. Access: Practitioner/Admin. Workflow: load appointment + patient + diseases (Tenant\\PatientMedicalHistory), family history, allergens (Tenant\\KnownAllergy), prior encounters → BedrockAIService.generateSummary → return bullets or fallback static summary. Source: Tenant\\AISummaryController@generateSummary.",
        "key_data_fields": [
          {
            "field_name": "appointment_id",
            "purpose": "Target appointment",
            "edit_constraints": "Required integer; validated server-side."
          }
        ],
        "user_actions": [
          "Generate Summary"
        ]
      },
      "/notes": {
        "page_title": "Notes Index",
        "module": "Clinical Documentation",
        "description": "List/create clinical notes. Access: Authenticated; typically Practitioner/Admin. Workflow: render list; create via Tenant\\NoteController.",
        "key_data_fields": [
          {
            "field_name": "title",
            "purpose": "Note heading",
            "edit_constraints": "Required on create; editable by author/admin."
          },
          {
            "field_name": "content",
            "purpose": "Note body",
            "edit_constraints": "Editable by author/admin until signed where applicable."
          }
        ],
        "user_actions": [
          "Create Note",
          "Reorder"
        ]
      },
      "/encounters/[encounter_id]/documents": {
        "page_title": "Encounter Documents",
        "module": "Clinical Documentation",
        "description": "Upload/list/manage documents for an encounter. Access: Practitioner/Admin. Workflow: upload to S3 via signed URL → store metadata → versioned updates. Source: Tenant\\EncounterDocumentController.",
        "key_data_fields": [
          {
            "field_name": "documents[]",
            "purpose": "Files linked to encounter",
            "edit_constraints": "Upload permitted to authorized roles; downloads open to same."
          }
        ],
        "user_actions": [
          "Upload Document",
          "View Document"
        ]
      },
      "/wallet": {
        "page_title": "Wallet Overview",
        "module": "Financials",
        "description": "Tenant wallet dashboard. Access: Admin/Finance roles. Workflow: aggregate balances; allow recalculation endpoint. Source: WalletController@index + Tenant Wallet API routes.",
        "key_data_fields": [
          {
            "field_name": "balances",
            "purpose": "Computed financial summary",
            "edit_constraints": "System computed; read-only."
          }
        ],
        "user_actions": [
          "View Wallet"
        ]
      },
      "/wallet/[wallet_id]/recalculate": {
        "page_title": "Recalculate Wallet",
        "module": "Financials",
        "description": "Recomputes wallet balance. Access: Admin/Finance. Workflow: backend recomputation from transactions; audited. Source: Tenant Wallet API controller.",
        "key_data_fields": [
          {
            "field_name": "wallet_id",
            "purpose": "Target wallet",
            "edit_constraints": "Required; Admin/Finance only."
          }
        ],
        "user_actions": [
          "Recalculate Balance"
        ]
      },
      "/my-details": {
        "page_title": "My Details",
        "module": "Profile",
        "description": "Role-aware profile editor. Access: Logged-in user (Patient/Practitioner). Workflow: GET shows profile; PUT updates allowed sections. Source: Tenant\\PatientDashboardController@myDetails/@updateMyDetails.",
        "key_data_fields": [
          {
            "field_name": "contact_info",
            "purpose": "User contact details",
            "edit_constraints": "Editable only by logged-in user (self-service)."
          }
        ],
        "user_actions": [
          "Update Details"
        ]
      },
      "/settings/organization": {
        "page_title": "Organization Settings",
        "module": "Settings",
        "description": "Initial setup and ongoing practice configuration. Access: Admin. Workflow: update practice profile → branding → time/locale → appointment rules; save may trigger cache refresh. Composed of Practice Details, Appearance, Time & Locale, Business & Compliance, and Appointment Settings tabs.",
        "key_data_fields": [
          {
            "field_name": "Practice Details",
            "purpose": "Legal/operational practice data (e.g., Practice Name, Contact Email)",
            "edit_constraints": "Admin-only; Practice Name is required."
          },
          {
            "field_name": "Appearance",
            "purpose": "Branding elements (Logo, Theme, Custom Color, Font)",
            "edit_constraints": "Admin-only; manages visual identity."
          },
          {
            "field_name": "Time & Locale",
            "purpose": "Time Zone, Locale, Date/Time Formats",
            "edit_constraints": "Admin-only; Time Zone is required and affects scheduling."
          },
          {
            "field_name": "Business & Compliance",
            "purpose": "Official identifiers (Tax ID, License Expiry, Address)",
            "edit_constraints": "Admin-only."
          },
          {
            "field_name": "Appointment Settings",
            "purpose": "Global defaults (Default Session Duration, Min/Max Advance Booking)",
            "edit_constraints": "Admin-only; Default Session Duration is required."
          }
        ],
        "user_actions": [
          "Edit Organization Settings",
          "Upload Logo",
          "Save"
        ]
      },
      "/organization/practice-details": {
        "page_title": "Update Practice Details (API)",
        "module": "Settings API",
        "description": "Updates OrganizationSetting values prefixed with practice_details_. Access: Admin with permission:view-settings. Workflow: POST validate → save settings. Source: routes/settings.php (organization.*).",
        "key_data_fields": [
          {
            "field_name": "practice_details_*",
            "purpose": "Atomic fields (name, contact, address)",
            "edit_constraints": "Admin-only; validated per field type."
          }
        ],
        "user_actions": [
          "Save"
        ]
      },
      "/organization/appearance": {
        "page_title": "Update Appearance (API)",
        "module": "Settings API",
        "description": "Updates appearance_* settings and logo S3 key. Access: Admin with permission:view-settings. Workflow: accept S3 key → compute proxy URL → persist. Source: SettingsController@updateAppearance.",
        "key_data_fields": [
          {
            "field_name": "appearance_theme_color",
            "purpose": "Theme color",
            "edit_constraints": "Admin-only"
          },
          {
            "field_name": "appearance_font_family",
            "purpose": "Brand font",
            "edit_constraints": "Admin-only"
          },
          {
            "field_name": "appearance_logo_s3_key",
            "purpose": "S3 key for logo",
            "edit_constraints": "Admin-only; must be valid key; MIME validated downstream."
          }
        ],
        "user_actions": [
          "Save"
        ]
      },
      "/settings/locations": {
        "page_title": "Locations",
        "module": "Administration",
        "description": "Manage clinic locations, including adding new sites, editing details, setting operating hours, and attaching practitioners. Access: Admin. Workflow: CRUD locations; configure operating hours; assign practitioners.",
        "key_data_fields": [
          {
            "field_name": "location_name",
            "purpose": "Name of the clinic site",
            "edit_constraints": "Admin-only; Required on creation."
          },
          {
            "field_name": "location_timezone",
            "purpose": "Time zone for this location",
            "edit_constraints": "Admin-only; Required; impacts scheduling and displays."
          },
          {
            "field_name": "operating_hours",
            "purpose": "Weekly hours the location is open",
            "edit_constraints": "Admin-only; must be defined before practitioner hours can be set."
          },
          {
            "field_name": "attach_practitioners",
            "purpose": "List of practitioners assigned to this location",
            "edit_constraints": "Admin-only; a practitioner must exist before they can be attached."
          },
          {
            "field_name": "practitioner_hours",
            "purpose": "Specific working hours for each assigned practitioner within location hours",
            "edit_constraints": "Admin-only; hours must be a subset of the location's operating hours."
          }
        ],
        "user_actions": [
          "Add New Location",
          "Edit Location Details",
          "Set Location Hours",
          "Attach Practitioners"
        ]
      },
      "/locations/[location_id]/operating-hours": {
        "page_title": "Operating Hours",
        "module": "Administration",
        "description": "Gets or updates operating hours for a location and coordinates with practitioner hours. Access: Admin (via settings pages) and location managers. Workflow: enable days → define time slots; disabling a day may prompt to remove practitioners’ hours (see disable-day). Source: routes/tenant.php (locations.operating-hours.get/update), Settings UI resources/js/pages/settings/Location/OperatingHours.tsx, LocationController.",
        "key_data_fields": [
          {
            "field_name": "day_of_week",
            "purpose": "Which day the slot applies to",
            "edit_constraints": "Admin/location-manager editable in UI."
          },
          {
            "field_name": "time_slots[]",
            "purpose": "Start/End ranges for the day",
            "edit_constraints": "Must not overlap; within reasonable business hours (enforced by UI/ops)."
          }
        ],
        "user_actions": [
          "Enable Day",
          "Add Time Slot",
          "Save"
        ]
      },
      "/locations/[location_id]/disable-day": {
        "page_title": "Disable Day (Cascade)",
        "module": "Administration",
        "description": "Disables a day for operating hours and removes matching practitioner availability for provided practitioners. Access: Admin/location-manager. Workflow: validate day enum → update OperatingHours (set is_enabled=false, 00:00–00:00) → delete rows in practitioner_availability for given practitioner_ids/day → commit. Source: LocationController@disableDay.",
        "key_data_fields": [
          {
            "field_name": "day",
            "purpose": "Target day of week",
            "edit_constraints": "Required; one of sunday..saturday."
          },
          {
            "field_name": "practitioner_ids[]",
            "purpose": "Practitioners affected",
            "edit_constraints": "Optional array of integers; Admin/location-manager only."
          }
        ],
        "user_actions": [
          "Confirm Disable Day"
        ]
      },
      "/practitioners": {
        "page_title": "Practitioners",
        "module": "Provider Management",
        "description": "List and manage practitioners linked to tenant. Access: Users with permission:view-practitioner. Workflow: search/paginate; invitation status via tenant pivot; profile picture proxied from S3. Source: Tenant\\PractitionerController@index.",
        "key_data_fields": [
          {
            "field_name": "search",
            "purpose": "Filter by name/email/title",
            "edit_constraints": "Editable by viewers; server sanitizes length and pattern."
          },
          {
            "field_name": "invitation_status",
            "purpose": "Link state to tenant",
            "edit_constraints": "System-derived; read-only."
          }
        ],
        "user_actions": [
          "Invite",
          "Link",
          "Edit",
          "Manage Availability",
          "Assign Services"
        ]
      },
      "/settings/practitioners/list": {
        "page_title": "Practitioner List and Management",
        "module": "Provider Management",
        "description": "Index view for practitioners. Allows adding a new practitioner (one-time Basic/Professional details entry) and editing ongoing assignments (Locations, Hours, Pricing). Access: Admin. Clinic cannot edit Basic Info or Professional Details after initial creation.",
        "key_data_fields": [
          {
            "field_name": "Add Practitioner",
            "purpose": "Initiates the one-time creation flow.",
            "edit_constraints": "Admin-only. Basic Info fields (first_name, last_name, email) and Professional Details are **locked** after initial save."
          },
          {
            "field_name": "Edit Practitioner",
            "purpose": "Opens the edit flow for ongoing management.",
            "edit_constraints": "Admin-only. Only the Locations Assignment and Pricing sections are editable."
          },
          {
            "field_name": "locations_assignment",
            "purpose": "Practitioner-to-location links and working hours.",
            "edit_constraints": "Admin-only; **Editable after creation**."
          },
          {
            "field_name": "pricing (service_offerings)",
            "purpose": "Toggle which services a practitioner offers and their custom fee.",
            "edit_constraints": "Admin-only; **Editable after creation**; custom fee overrides default service price."
          }
        ],
        "user_actions": [
          "Add Practitioner",
          "Edit Locations/Hours/Pricing"
        ]
      },
      "/settings/practitioners/invitations": {
        "page_title": "Practitioner Invitations",
        "module": "Provider Management",
        "description": "List of pending or failed practitioner invitations, allowing for resend or revocation. Access: Admin.",
        "key_data_fields": [
          {
            "field_name": "email",
            "purpose": "Invited email address",
            "edit_constraints": "Read-only."
          },
          {
            "field_name": "status",
            "purpose": "Invitation state (e.g., pending, accepted, failed)",
            "edit_constraints": "System-derived; read-only."
          },
          {
            "field_name": "Resend Invitation",
            "purpose": "Sends a new invitation link.",
            "edit_constraints": "Admin-only action."
          }
        ],
        "user_actions": [
          "Resend Invitation",
          "Revoke Invitation"
        ]
      },
      "/practitioners/basic-info": {
        "page_title": "Save Practitioner Basic Info",
        "module": "Provider Management",
        "description": "Creates or updates basic info. Access: permission:add-practitioner (create) and permission:update-practitioner (update). Workflow: validate fields → for existing, if completed basic info then only the practitioner themselves (user_id match) can edit; supports S3 file keys for profile and documents; links practitioner to tenant upon creation. Source: Tenant\\PractitionerController@storeBasicInfo.",
        "key_data_fields": [
          {
            "field_name": "first_name",
            "purpose": "Given name",
            "edit_constraints": "required|string|max:255; Admin/Scheduler until completed; then practitioner self-service only. **LOCKED by clinic post-creation**."
          },
          {
            "field_name": "last_name",
            "purpose": "Family name",
            "edit_constraints": "required|string|max:255; same as above. **LOCKED by clinic post-creation**."
          },
          {
            "field_name": "email",
            "purpose": "Contact and login mapping",
            "edit_constraints": "required|email|max:255; immutable post-create except by practitioner self or admin process. **LOCKED by clinic post-creation**."
          },
          {
            "field_name": "profile_picture_s3_key",
            "purpose": "S3 image key",
            "edit_constraints": "optional|string; Admin/Scheduler or practitioner; proxied via /profile-picture-proxy."
          }
        ],
        "user_actions": [
          "Save Basic Info"
        ]
      },
      "/practitioners/combined-details": {
        "page_title": "Save Combined Practitioner Details",
        "module": "Provider Management",
        "description": "Create/update both basic and professional details in one step. Access: permission:add-practitioner or permission:update-practitioner. If both basic info and professional details already saved, form becomes read-only and redirects to locations tab. Source: Tenant\\PractitionerController@storeCombinedDetails.",
        "key_data_fields": [
          {
            "field_name": "credentials[]",
            "purpose": "Degrees/certifications",
            "edit_constraints": "required|array|min:1; Admin/Scheduler until first save; afterwards **LOCKED by clinic** via this form."
          },
          {
            "field_name": "license_number",
            "purpose": "Professional license",
            "edit_constraints": "required|string|max:100; masked in certain flows; same **LOCKED** rule."
          },
          {
            "field_name": "primary_specialties[]",
            "purpose": "Primary specialties",
            "edit_constraints": "required|array|min:1; same **LOCKED** rule."
          },
          {
            "field_name": "resume_files_s3_keys[]",
            "purpose": "CV uploads (S3)",
            "edit_constraints": "optional|array of strings; merged with existing."
          }
        ],
        "user_actions": [
          "Save Combined Details"
        ]
      },
      "/practitioners/[practitioner_id]/locations/[location_id]/availability": {
        "page_title": "Practitioner Location Availability",
        "module": "Provider Management",
        "description": "Get/Set clinic hours for a practitioner at a location. Access: permission:update-practitioner (POST); view requires link to tenant. Hours must be within the location's operating hours. Source: Tenant\\PractitionerController@getLocationAvailability/storeLocationAvailability.",
        "key_data_fields": [
          {
            "field_name": "availability_schedule",
            "purpose": "Map day→array of time slots {start,end}",
            "edit_constraints": "required|array (POST); replaces existing; Admin/Scheduler with update-practitioner permission. Must respect Location Operating Hours."
          }
        ],
        "user_actions": [
          "View Availability",
          "Update Availability"
        ]
      },
      "/practitioners/[practitioner_id]/services": {
        "page_title": "Practitioner Services",
        "module": "Provider Management",
        "description": "Get/Set services offered by practitioner with custom price/duration. Access: permission:update-practitioner for POST. Custom price/duration overrides the service default. Source: Tenant\\PractitionerController@getPractitionerServices/storePractitionerServices.",
        "key_data_fields": [
          {
            "field_name": "services[].pivot.is_offered",
            "purpose": "Offer toggle",
            "edit_constraints": "boolean; false removes pivot row."
          },
          {
            "field_name": "services[].pivot.custom_price",
            "purpose": "Price override (fee)",
            "edit_constraints": "nullable|numeric|min:0; Admin/Scheduler with update-practitioner. Overrides default service price."
          },
          {
            "field_name": "services[].pivot.custom_duration_minutes",
            "purpose": "Duration override (minutes)",
            "edit_constraints": "nullable|integer|min:15|max:480."
          }
        ],
        "user_actions": [
          "Assign Services",
          "Set Pricing"
        ]
      },
      "/practitioners/pricing": {
        "page_title": "Practitioner Pricing",
        "module": "Provider Management",
        "description": "Store pricing payload on practitioner. Access: permission:update-practitioner. Workflow: validates practitioner_id and payload; updates model. Source: Tenant\\PractitionerController@storePricing.",
        "key_data_fields": [
          {
            "field_name": "service_pricing",
            "purpose": "Pricing map for services",
            "edit_constraints": "optional|array; Admin/Scheduler with update-practitioner."
          }
        ],
        "user_actions": [
          "Save Pricing"
        ]
      },
      "/settings/services": {
        "page_title": "Service Management",
        "module": "Settings",
        "description": "Manage the clinic's catalog of services (treatments, sessions, etc.). Defines default price and status. Access: Admin. Practitioner-specific pricing is managed elsewhere.",
        "key_data_fields": [
          {
            "field_name": "service_name",
            "purpose": "Human-readable name of the service",
            "edit_constraints": "Admin-only; Required."
          },
          {
            "field_name": "delivery_mode",
            "purpose": "How the service is provided (in_person, virtual)",
            "edit_constraints": "Admin-only; Enum value required."
          },
          {
            "field_name": "default_price",
            "purpose": "The standard price for this service",
            "edit_constraints": "Admin-only; overridden by practitioner-specific pricing."
          },
          {
            "field_name": "status",
            "purpose": "Service availability (active, inactive, archived)",
            "edit_constraints": "Admin-only; affects booking availability."
          }
        ],
        "user_actions": [
          "Add Service",
          "Edit Service",
          "Archive Service"
        ]
      },
      "/users": {
        "page_title": "Users",
        "module": "Administration",
        "description": "Manage tenant users (RBAC). Access: Admin. Workflow: index/create/edit with role assignment endpoint. Source: routes/tenant.php (users resource).",
        "key_data_fields": [
          {
            "field_name": "roles[]",
            "purpose": "Role assignments",
            "edit_constraints": "Admin-only; via PATCH users/{user}/role."
          }
        ],
        "user_actions": [
          "Invite User",
          "Assign Roles",
          "Archive/Restore"
        ]
      },
      "/roles": {
        "page_title": "Roles",
        "module": "Administration",
        "description": "RBAC role management. Access: Admin. Workflow: create/edit/delete roles; attach permissions used by controllers (e.g., view-practitioner, add-practitioner, update-practitioner). Source: RoleController.",
        "key_data_fields": [
          {
            "field_name": "permissions[]",
            "purpose": "Grants capabilities to role",
            "edit_constraints": "Admin-only."
          }
        ],
        "user_actions": [
          "Create Role",
          "Assign Permissions"
        ]
      },
      "/public-portal": {
        "page_title": "Public Portal Home",
        "module": "Public Portal",
        "description": "Tenant-branded public site. Access: Public. Workflow: services/locations/staff/booking flows. Source: PublicPortalController.",
        "key_data_fields": [
          {
            "field_name": "services",
            "purpose": "Catalog for booking",
            "edit_constraints": "Read-only to public; Admin edits via settings/services."
          }
        ],
        "user_actions": [
          "Browse Services",
          "Book Appointment"
        ]
      }
    }
  }
}