# Simafri MCP server

Your Simafri account from your assistant: websites, applications, VPS servers, email addresses and
domains.

This is the official MCP server for a [Simafri](https://www.simafri.com/en/) account. It is hosted:
there is nothing to install and no package to build. Point your MCP client at the endpoint below and
your assistant works on the account of the person who connected it.

```
https://mcp.simafri.com/v1/mcp
```

- **Transport**: Streamable HTTP
- **Authentication**: OAuth 2.1 with PKCE, authorized in one click by the person whose account the
  assistant works on (a Client ID Metadata Document or dynamic registration)
- **Official registry**: [`com.simafri/website-vps-hosting`](https://registry.modelcontextprotocol.io)

## What your assistant can do

A connection acts for the person who authorized it and reaches exactly what they see on screen:
every person on the account works on its websites, and the account holder also runs its
applications, its servers and its email addresses.

**Websites**: `site_list`, `site_show`, pages and posts with `site_documents`, `site_document`,
`site_document_write` and `site_document_action` (publish, schedule, unpublish, trash), the menu
(`site_menu`), media (`site_media`), redirects (`site_redirections`), forms and their submissions
(`site_formulaires`, `site_soumissions`), visits (`site_arrivees`), the site log (`site_journal`)
and every version, restorable (`site_versions`, `site_version_restore`).

**Real estate listings and animals for adoption**, for the sites that carry them: `site_annonces`,
`site_annonce_write`, `site_annonce_action`, `site_annonces_reglages`; `site_adoptions`,
`site_adoption_write`, `site_adoption_action`, `site_adoptions_reglages`.

**Applications** on [Secured App Hosting](https://www.simafri.com/en/app-hosting/), free and paid:
`app_list` and `app_show`; the code and its publications with `app_source`, `app_publish`,
`app_publications` and `app_settings`; `app_logs`, `app_restart` and environment variables
(`app_variables`); databases (`app_database`), file access (`app_sftp`) and, for an application that
has a control panel, its password (`app_panel_password`). Paid plans add workers (`app_workers`),
scheduled tasks (`app_tasks`), a Redis-compatible cache (`app_cache`), up to 50 domains and
subdomains for the same application (`app_addresses`) and restore points (`app_restore_point`,
`app_restore_point_list`, `app_restore_point_rollback`). Plans and orders: `app_plans`, `app_order`,
`app_change_plan`. The free application: `app_free_request`, `app_free_confirm_email`,
`app_check_dns`, `app_resume` and `app_delete`.

**VPS servers**: `vps_servers`, `vps_plans`, `vps_order`, `vps_power`, `vps_ssh_keys`,
`vps_domains`, `vps_https_proxy`, `vps_reinstall`, restore points with `vps_restore_point`,
`vps_restore_point_list` and `vps_restore_point_rollback`, and the free VPS programs with
`vps_free_apply`, `vps_free_dossier`, `vps_free_status` and `vps_free_activate`.

**Email addresses and domains** of [Simafri Suite](https://www.simafri.com/en/suite/):
`suite_account`, `suite_domains`, `suite_domain_setup`, `suite_domain_verify`,
`suite_domain_dmarc_advance`, `suite_address_create`, `suite_address_password`,
`suite_address_redirect`, `suite_address_internal_redirect`, `suite_address_auto_reply`,
`suite_address_entrust`, `suite_address_storage_limit`, `suite_address_revoke`, and storage with
`suite_storage_quote` and `suite_storage_buy`. The mail itself is served by the
[Simafri Suite MCP server](https://github.com/simafri/simafri-suite-mcp).

**Support**: `contact_support` writes to the Simafri team in the person's name,
`list_support_threads` and `get_support_thread` read the threads and the team's answers.

## Design notes for agents

- Writing never publishes: publishing, scheduling and trashing are separate gestures, recorded in
  the site log in the person's name. Nothing is erased, and every version can be restored.
- A document is read again right before it is changed, and a change carries the version it was
  read at, so that nothing the person just wrote is overwritten.
- Every tool carries `readOnlyHint` and `destructiveHint`, so your assistant knows when to ask before
  it erases, cuts or replaces something. Reinstalling a server or deleting a free application also
  asks for its name, confirmed by the person.
- The value of an environment variable is never returned: a value replaced or removed is gone.
- Buying storage, a server or an application plan issues a proforma for the account holder to pay:
  no tool charges anything.
- Users are unlimited on a Simafri account: creating an email address costs nothing.

Documentation: [websites](https://docs.simafri.com/en/serenity/assistant-ia),
[VPS Pro](https://docs.simafri.com/en/vps-pro/assistant-ia),
[VPS Ultra](https://docs.simafri.com/en/vps-ultra/assistant-ia).

## Company

Simafri is a trade name operated by Sels de Rehy, LLC, a limited liability company incorporated in
the State of Delaware, United States, serving clients worldwide.

Terms and privacy: [simafri.com/en/terms](https://www.simafri.com/en/terms/),
[simafri.com/en/privacy-policy](https://www.simafri.com/en/privacy-policy/).
