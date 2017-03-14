For organizations who have incoming transfers, we run 13 separate queries when running `services.applications_service.get_applications_index_for_org_user`.

```sql
-- get the profile
SELECT
	"user_accounts_userprofile"."id",
	"user_accounts_userprofile"."name",
	"user_accounts_userprofile"."user_id",
	"user_accounts_userprofile"."organization_id",
	"user_accounts_userprofile"."should_get_notifications"
FROM "user_accounts_userprofile"
	WHERE "user_accounts_userprofile"."user_id" = 5

-- get the users organization
SELECT
	"user_accounts_organization"."id",
	"user_accounts_organization"."name",
	"user_accounts_organization"."slug",
	"user_accounts_organization"."county_id",
	"user_accounts_organization"."website",
	"user_accounts_organization"."blurb",
	"user_accounts_organization"."is_receiving_agency",
	"user_accounts_organization"."is_accepting_applications",
	"user_accounts_organization"."is_checking_notifications",
	"user_accounts_organization"."is_live",
	"user_accounts_organization"."requires_rap_sheet",
	"user_accounts_organization"."requires_declaration_letter",
	"user_accounts_organization"."show_pdf_only",
	"user_accounts_organization"."short_confirmation_message",
	"user_accounts_organization"."long_confirmation_message",
	"user_accounts_organization"."short_followup_message",
	"user_accounts_organization"."long_followup_message",
	"user_accounts_organization"."address",
	"user_accounts_organization"."phone_number",
	"user_accounts_organization"."email",
	"user_accounts_organization"."notify_on_weekends",
	"user_accounts_organization"."can_transfer_applications"
FROM "user_accounts_organization"
	WHERE "user_accounts_organization"."id" = 4

-- check the count for pagination
SELECT
	COUNT(*) FROM (
		SELECT DISTINCT
			"intake_application"."id" AS Col1,
			"intake_application"."created" AS Col2,
			"intake_application"."updated" AS Col3,
			"intake_application"."organization_id" AS Col4,
			"intake_application"."formsubmission_id" AS Col5,
			"intake_application"."was_transferred_out" AS Col6
		FROM "intake_application"
			WHERE "intake_application"."organization_id" = 4) subquery

-- get the page of applications
SELECT DISTINCT
	"intake_application"."id",
	"intake_application"."created",
	"intake_application"."updated",
	"intake_application"."organization_id",
	"intake_application"."formsubmission_id",
	"intake_application"."was_transferred_out"
FROM "intake_application"
	WHERE "intake_application"."organization_id" = 4
	ORDER BY "intake_application"."created" DESC LIMIT 3

-- get related form submissions
SELECT
	"intake_formsubmission"."id",
	"intake_formsubmission"."applicant_id",
	"intake_formsubmission"."duplicate_set_id",
	"intake_formsubmission"."answers",
	"intake_formsubmission"."first_name",
	"intake_formsubmission"."last_name",
	"intake_formsubmission"."dob",
	"intake_formsubmission"."ssn",
	"intake_formsubmission"."last_four",
	"intake_formsubmission"."drivers_license_or_id",
	"intake_formsubmission"."case_number",
	"intake_formsubmission"."phone_number",
	"intake_formsubmission"."alternate_phone_number",
	"intake_formsubmission"."email",
	"intake_formsubmission"."old_uuid",
	"intake_formsubmission"."anonymous_name",
	"intake_formsubmission"."date_received"
FROM "intake_formsubmission"
	WHERE "intake_formsubmission"."id" IN (32, 33, 30)
	ORDER BY "intake_formsubmission"."date_received" DESC

-- get related status updates
SELECT
	"intake_statusupdate"."id",
	"intake_statusupdate"."created",
	"intake_statusupdate"."updated",
	"intake_statusupdate"."status_type_id",
	"intake_statusupdate"."additional_information",
	"intake_statusupdate"."author_id",
	"intake_statusupdate"."application_id",
	"intake_statusupdate"."other_next_step"
FROM "intake_statusupdate"
	WHERE "intake_statusupdate"."application_id" IN (43, 44, 77)

-- get related status types
SELECT 
	"intake_statustype"."id",
	"intake_statustype"."label",
	"intake_statustype"."display_name",
	"intake_statustype"."template",
	"intake_statustype"."help_text",
	"intake_statustype"."slug",
	"intake_statustype"."is_active",
	"intake_statustype"."is_a_status_update_choice"
FROM "intake_statustype"
	WHERE "intake_statustype"."id" IN (5, 6)

-- get incoming transfers
SELECT 
	"intake_applicationtransfer"."id",
	"intake_applicationtransfer"."created",
	"intake_applicationtransfer"."updated",
	"intake_applicationtransfer"."status_update_id",
	"intake_applicationtransfer"."new_application_id",
	"intake_applicationtransfer"."reason"
FROM "intake_applicationtransfer"
	WHERE "intake_applicationtransfer"."new_application_id" IN (43, 44, 77)

-- get status updates for incoming transfers
SELECT 
	"intake_statusupdate"."id",
	"intake_statusupdate"."created",
	"intake_statusupdate"."updated",
	"intake_statusupdate"."status_type_id",
	"intake_statusupdate"."additional_information",
	"intake_statusupdate"."author_id",
	"intake_statusupdate"."application_id",
	"intake_statusupdate"."other_next_step"
FROM "intake_statusupdate"
	WHERE "intake_statusupdate"."id" IN (77)

-- get the old transferred application
SELECT 
	"intake_application"."id", "intake_application"."created", "intake_application"."updated", "intake_application"."organization_id", "intake_application"."formsubmission_id", "intake_application"."was_transferred_out"
FROM "intake_application"
	WHERE "intake_application"."id" IN (41)

-- get the sending organization
SELECT 
	"user_accounts_organization"."id", "user_accounts_organization"."name", "user_accounts_organization"."slug", "user_accounts_organization"."county_id", "user_accounts_organization"."website", "user_accounts_organization"."blurb", "user_accounts_organization"."is_receiving_agency", "user_accounts_organization"."is_accepting_applications", "user_accounts_organization"."is_checking_notifications", "user_accounts_organization"."is_live", "user_accounts_organization"."requires_rap_sheet", "user_accounts_organization"."requires_declaration_letter", "user_accounts_organization"."show_pdf_only", "user_accounts_organization"."short_confirmation_message", "user_accounts_organization"."long_confirmation_message", "user_accounts_organization"."short_followup_message", "user_accounts_organization"."long_followup_message", "user_accounts_organization"."address", "user_accounts_organization"."phone_number", "user_accounts_organization"."email", "user_accounts_organization"."notify_on_weekends", "user_accounts_organization"."can_transfer_applications"
FROM "user_accounts_organization"
	WHERE "user_accounts_organization"."id" IN (5) ORDER BY "user_accounts_organization"."name" ASC

-- get the sending author
SELECT 
	"auth_user"."id", "auth_user"."password", "auth_user"."last_login", "auth_user"."is_superuser", "auth_user"."username", "auth_user"."first_name", "auth_user"."last_name", "auth_user"."email", "auth_user"."is_staff", "auth_user"."is_active", "auth_user"."date_joined"
FROM "auth_user"
	WHERE "auth_user"."id" IN (3)

-- get the sending profile
SELECT 
	"user_accounts_userprofile"."id", "user_accounts_userprofile"."name", "user_accounts_userprofile"."user_id", "user_accounts_userprofile"."organization_id", "user_accounts_userprofile"."should_get_notifications"
FROM "user_accounts_userprofile"
	WHERE "user_accounts_userprofile"."user_id" IN (3)

```