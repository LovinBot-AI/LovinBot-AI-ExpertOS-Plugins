# Funnel Config MCP — Tool Catalog

Tools grouped by concern; none is called directly: find it with `find_tools`, run it with the `run_with` it returns (SKILL.md, *How to call tools*).
⚠ = destructive / real-effect → `run_sensitive` (preview, then the operator confirms). `run_with` from `find_tools` wins over this file. Output mirrors the admin REST schemas.

Tools of an app that is switched off in **Admin › Apps** (or paused because a required app is off) are hidden from `find_tools` and refused on call with `"<App> is off for this workspace. Turn it on in Admin › Apps."`. Core tools (media, leads, skill packs, GitHub installations, site homepage SEO) are always available. A tool needs the same app(s) as its admin screen: course SEO = Courses; funnel email templates and `get_funnel_analytics` = Funnels; orders (`funnel_orders_summary`, `list_funnel_orders`, `get_funnel_order`, `list_course_orders`, `get_course_order`) and `create_manual_order` = Sales; broadcasts = Funnels **and** Email (both must be on).

**Plan limits.** Write tools can be refused by the workspace's plan. `[code: plan_limit_reached]` (409; `limit_key`, `limit`, `used`, `plan`) means a quota is full: `courses` (`publish_course`), `skill_packs` / `digital_products` (`create_product`, `update_product` deliverable), `funnels` (`set_funnel_status` to published), `members`, `paid_students` (`enroll_course_students`, `enroll_course_leads`, `create_manual_order`, `grant_gift_directly`, `publish_course`), `campaign_emails_month` (`send_broadcast`, schedule, retry) and `storage_bytes` (`upload_media`). `[code: plan_feature_locked]` (403; `feature_key`, `required_plan`) means the plan lacks a feature: `private_repo` (`connect_skill_pack_repo`, `sync_skill_pack`), `sepay` (payment accounts, funnel payment pin), `studio_layout`. `[code: course_not_published]` (409) means a funnel or product would sell a draft course (`set_funnel_status`, `update_product`): publish the course first. An app locked by the plan is hidden and refused with `"<App> is not included in this workspace's plan."` (public pages and checkout keep running). Explain these to the operator (upgrade the plan or free a slot); never retry or work around them.

## Products
- `list_products(kind?)` — list with totals; `kind` = `course`|`skill_pack`|`external`. Each product: id, name, description, base_price, `deliverable` ({type, id, title, slug} or null), `kind`.
- `get_product(product_id)` — one product incl. its deliverable.
- `create_product(name, base_price?, description?, deliverable_type?, deliverable_id?)` — a product is the offer (name/price) + what buyers receive: ONE course or ONE skill pack (`deliverable_type` + `deliverable_id`), or nothing in-system (omit / `deliverable_type="external"`) — external products are delivered by the funnel's email templates + success page. A funnel needs an existing product, so create one here first.
- `update_product(product_id, name?, description?, base_price?, deliverable_type?, deliverable_id?)` — omit `deliverable_type` to keep the deliverable; `"external"` clears it. A new deliverable applies to future buyers of every funnel selling the product; past buyers keep theirs. Price/name changes refresh published funnels' landing cache.
- `delete_product(product_id)` ⚠ — permanent; its course / pack is kept. Blocked (`product_has_funnels`) while any funnel uses it.

## Funnels
- `list_funnels(product_id?, status?)` — short rows with totals, `thumbnail_url`, `event_at` and `event_duration_hours`; config, variables and tracking are in `get_funnel`.
- `get_funnel(funnel_id)` — full funnel incl. checkout/success config + variables.
- `create_funnel(product_id, title, slug, zalo_link?, thumbnail_url?, event_at?, event_duration_hours?)` — starts `draft`. Card and event fields: see `update_funnel`.
- `update_funnel(funnel_id, title?, slug?, zalo_link?, checkout_config?, success_config?, variables?, variables_meta?, thumbnail_url?, event_at?, event_duration_hours?)` — refreshes landing cache. `checkout_config` is replaced whole (read `get_funnel` first): `template` (`split-hero`|`header-band`|`order-sidebar`), `section_max_width` (880|1024|1200), `headline`, `message`, `custom_html`, `use_custom_html` (bool — off keeps the HTML but shows headline/message), `pay_minutes` (15|30|60, default 15).
  - `thumbnail_url`: 16:9 image of the funnel's card on Home (1280×720, at least 640×360); `""` clears it. Without one the card uses the landing's SEO `og_image_url`, else a text cover. Own image → `open_media_uploader(purpose="banner")`.
  - `event_at`: start of the workshop / live event, `YYYY-MM-DDTHH:MM` in Vietnam time or ISO with an offset; `""` clears it. A funnel with `event_at` is an event. `event_duration_hours`: whole hours 1–72, default 5; the Home card leaves when the event ends.
- `get_home_events()` — events section of the Home page: `{settings: {mode, window_days, funnel_ids}, showing_now, home_url, funnels}`. `showing_now` = the cards visitors see (`event_at`, `cover_url`, `price`, `final_price` after the auto-apply code); `funnels` = every non-archived funnel to pick from, with `thumbnail_url` and `seo_image_url`.
- `update_home_events(mode?, window_days?, funnel_ids?)` — live at once; send only what changes. `mode`: `selected` (only `funnel_ids`) | `upcoming` (every published funnel starting within `window_days`, 7|30). `funnel_ids` replaces the whole list (`[]` = none; unknown or archived id = error). Drafts show once published; nothing to show = the section is hidden. Moving or hiding the section itself: Home customize panel, no tool.
- `clone_funnel_tool(funnel_id, slug, title?)` — deep copy into a new draft funnel (keeps the thumbnail and event length, not `event_at`).
- `set_funnel_status(funnel_id, status)` ⚠ — publish/unpublish.
- `delete_funnel(funnel_id)` ⚠ — permanent.

## Landing & SEO
- `get_landing(funnel_id)`, `update_landing_seo(funnel_id, …)`.
- `list_sections(funnel_id)` (slim directory — no html), `get_section(funnel_id, section_id)` (one section WITH html), `create_section(funnel_id, …)`, `update_section(section_id, …)`, `reorder_sections(funnel_id, ordered_ids)`.
- `delete_section(section_id)` ⚠.
- Section writes + `list_sections` return a slim receipt (`html_length`, not the html body) to stay under the remote-MCP connector's response-size limit; use `get_section` to read a section's current html before editing. `update_section` is a true partial patch — pass only the fields you change.
- Anchors must be unique within a landing; all writes refresh the landing cache.

## Course & Site SEO
_Course SEO needs Courses; site SEO is core (always available)._
- `get_course_seo(course_id)` — read raw SEO fields + resolved metadata for a course.
- `update_course_seo(course_id, …)` — update course SEO fields (empty string clears; omitting leaves unchanged); returns raw + resolved metadata. Prompts: `seo_audit_course`.
- `get_site_seo()` — read raw SEO fields + resolved metadata for the root site homepage.
- `update_site_seo(…)` — update root site homepage SEO fields (empty string clears; omitting leaves unchanged); returns raw + resolved metadata. Prompts: `seo_setup_site`.
- SEO images (course, site, landing): `og_image_url` / `twitter_image_url` 1.91:1 (1200×630), `favicon_url` 1:1 (e.g. 512×512). Operator's own image → `open_media_uploader(purpose='og_image' | 'favicon')`, then pass the returned `url`.


## Variables
- `get_variables(funnel_id)`, `update_variables(funnel_id, variables, variables_meta?)`.
- `variables_meta` = `{key: {name?, description?, type?}}`. `type` is `text` (default) | `number` | `date` | `time` | `datetime` | `link`; values are checked per type (number `-12.5`, date `YYYY-MM-DD`, time `HH:MM`, datetime `YYYY-MM-DDTHH:MM`, link must start with `http://` or `https://`; empty is allowed). The `{{key}}` substitution is always the raw string.
- Reserved system keys are rejected as custom keys (error, nothing saved): `product_name`, `funnel_title`, `price`, `discounted_price`, `discount_percent`, `checkout_url`, `success_url`, `zalo_link`, `skills_dashboard_url`, `customer_name`, `customer_email`, `order_code`, `order_total`, `brand_name`.

## Email templates
- `list_email_templates(funnel_id)`, `update_email_template(funnel_id, template_key, enabled?, subject?, html_body?)`, `preview_email_template(funnel_id, template_key)`.
- `test_send_email(funnel_id, template_key, to_email)` ⚠ — real send to one address. Sends from the tenant's verified sending domain when one is verified (Email → Sending); otherwise the platform sender. Returns `[code: recipient_suppressed]` (422, address on suppression list) or `[code: daily_limit_reached]` (429, platform daily cap) instead of a false `sent`; never gated by 409 (sender AUTO).
- Editable keys: `receipt`, `waiting_payment`, `payment_rejected` (course / skill-pack credential emails use built-in wording). `payment_rejected` is sent to the buyer when the owner rejects a manual bank-transfer order and also offers `{{reject_reason}}`. Variables include `{{brand_name}}` (tenant name) and `{{payment_deadline_note}}` (deadline line for SePay orders, "tap I have transferred" hint for manual-transfer orders).

## Notification settings (core)
Automatic (transactional) emails the platform sends for the workspace: to the expert (`owner_*`) and to students (`learner_*`). Not tied to an app switch.
- `list_notification_settings()` → `{items, total}`; each item `{type, audience ('owner'|'learner'), enabled, locked, default_enabled, updated_at}` in display order. Types: `owner_new_order`, `owner_order_awaiting`, `owner_new_student`, `owner_weekly_digest`, `owner_system`, `learner_order_confirmation`, `learner_enrollment`, `learner_study_reminder`.
- `update_notification_setting(type, enabled)` — turn one type on/off; returns the updated item. Changes behaviour only, sends nothing. `owner_system` (domain / payment account / email sending problems) is `locked`: always on, returns `[code: notification_type_locked]` (422). Unknown `type` → tool error listing the valid values.
- Funnel orders: the learner order confirmation is sent only when `learner_order_confirmation` is on AND the funnel's own email template (`receipt`, see Email templates) is enabled. Owner emails always come from the platform sender; learner emails from the verified sending domain when connected (Email → Sending), else the platform sender.

## Notification email drafts and publish (core)
Student emails whose text the operator can customize (`learner_order_confirmation`, `learner_enrollment`, `learner_study_reminder`, `learner_course_update`, `learner_verify_email`, `learner_verify_email_course`, `learner_password_reset`, `learner_account_created`). The agent writes a **draft** (nothing is published, no email is sent), then publishes it only when the operator agrees. There is one draft slot per email; saving replaces it (including a draft the operator wrote), so call `get_notification_email_template` first and edit from its content.
- `list_notification_emails()` → `{items, total}`; each item `{type, status ('default'|'customized'), has_draft}`.
- `get_notification_email_template(type)` → `{type, status, has_draft, draft_source ('admin'|'agent'|null), content_source ('draft'|'published'|'default'), subject, preheader, html_body, variables}`; each variable `{key, group, required, example, raw_html, secret, text_only, deprecated}`. Unknown or non-editable `type` → tool error listing the valid types.
- `save_notification_email_draft(type, subject, html_body, preheader?)` — stores the draft with source `agent`; returns `{type, status, has_draft, draft_source, draft_updated_at, published: false}`. Limits: subject and preheader 300 chars, html_body 200000. `html_body` must contain every `required` variable as a `{{key}}` token, otherwise `[code: notification_template_missing_variable]` lists the missing keys and nothing is saved. A `secret` variable (login / account links: `course_link`, `verify_link`, `reset_link`, `unsubscribe_link`) is accepted only as the exact `href` of an `<a>` tag (`<a href="{{course_link}}">Học ngay</a>`); the one exception is the `text_only` secret `temp_password` (`learner_account_created` only), accepted only as plain text in the body (`<strong>{{temp_password}}</strong>`), never in an href, attribute or the subject; the deprecated `account_block` renders empty, do not use it. Anywhere else (image `src`, other attribute, longer URL, plain text, subject) the draft is refused with `[code: notification_template_secret_misplaced]` and nothing is saved.
- `publish_notification_email(type)` — makes the saved draft the email students receive from now on and clears the draft; returns `{type, status: 'customized', has_draft: false, published: true, subject}`. ⚠: show the operator the draft (or summarise the changes) and ask first. No draft → `[code: notification_template_no_draft]`; a draft missing a required variable → `[code: notification_template_missing_variable]`; misplaced secret → `[code: notification_template_secret_misplaced]`. Sends no email now.
- Writing rules: Vietnamese copy; HTML with **inline styles** only (no `<style>`, `<script>`, external CSS; the server sanitizes on publish); use `{{key}}` tokens for personal data, never hard-code a name; place a `raw_html` variable (e.g. `{{lesson_list}}`) as its own block, never inside an attribute; use a `secret` variable only as `<a href="{{key}}">`, except a `text_only` secret (`{{temp_password}}` of `learner_account_created`), which goes as plain text in the body (e.g. `<strong>{{temp_password}}</strong>`) and never in an href, attribute, style or subject; a `deprecated` variable (`{{account_block}}`) renders empty, do not use it. `learner_account_created` is the one email a brand-new account gets (login email + temporary password + `{{login_url}}` + `{{expires_at}}`); it is locked on, and the learner must change the password on first login. After saving, ask the operator whether to publish now (`publish_notification_email` with `confirm=true`) or review the draft banner in **Admin › Email › Notifications** first. Do not claim the email is live before publish succeeds.

## Broadcasts
_Funnel campaigns: needs Funnels and Email._
- `list_broadcasts(funnel_id)`, `get_broadcast(cid)`, `create_broadcast(funnel_id, …)`, `update_broadcast(cid, …)`.
- `send_broadcast(cid)` ⚠ — real dispatch to the audience. Requires a verified sending domain (Email → Sending); otherwise returns code `email_sending_not_connected` (409). Scheduled campaigns wait while no sending domain is verified and resume once it is. Suppressed recipients and send-time limits are not reported in this response.

## Leads (read-only)
- `list_leads(funnel_id?, status?, email?, converted?, created_from?, created_to?, …)`.
- `export_leads(…same filters…)` — returns CSV text; deliver to the operator only.
- Leads over the plan's lead limit come back masked (`masked: true`, email `a***@domain`, name/phone null) and never match an `email` search.

## Discounts
- `list_discounts(…)`, `get_discount(discount_id)` — includes scopes + default owners.
- `create_discount(code, discount_type, discount_value, starts_at?, ends_at?, max_redemptions?, is_active?, scopes?, defaults?)`, `update_discount(discount_id, …subset…)` — `discount_value` is a number >0: `percent` ≤100 with up to 2 decimals (e.g. `12.5`), `fixed` = whole VND amount (no decimals); responses return it as a JSON number. A partial update keeps the stored type/value pair valid (error otherwise). `defaults` = owners (funnel/course) to auto-apply the code on: ONE default per funnel/course, so the new code REPLACES that owner's current default; an owner outside this workspace is a 404 and nothing is created.
- `set_discount_scope(discount_id, scopes)` — replace the applicability whitelist; empty = global; a scope owner outside this workspace is a 404.
- `set_discount_default(discount_id, owner_type, owner_id)` — makes the code the auto-apply (default) code of that funnel/course. It REPLACES the owner's current default (one per funnel/course; the same code again = no-op). Must be within a non-empty scope (else error); an owner outside this workspace is a 404.
- `unset_discount_default(discount_id, owner_type, owner_id)`.
- `delete_discount(discount_id)` ⚠.

## Media
- `list_media(kind?, search?, page?, page_size?)` — newest first; items carry `width`/`height` (px, null for legacy uploads).
- `upload_media(filename, url? | base64_data?)` — upload from a URL or base64; jpg/png/webp/gif ≤ 15 MB, must be a valid image (else 400). `url` must be public https (fetched server-side; private/internal addresses, redirects to them, non-image content or oversize → refused with a download error). Returns the asset incl. `width`/`height`. To host an outside image as a lesson banner: `upload_media(url=…)`, then pass the returned `url` as `banner_url`. `base64_data` travels inside the MCP request (capped at 4 MB, about a 3 MB file): shrink first.
- `open_media_uploader(purpose?, reason?)` — shows the in-chat upload box (MCP Apps; Claude, ChatGPT): the operator picks/drags up to 10 images from their computer, the browser shrinks each (≤ 2560 px, ~2 MB) and stores it; the box then posts one chat message `name → media_id, url, WxH` in pick order (none → `list_media`). `purpose` = `course_thumbnail` | `lesson_banner` | `banner` (16:9; blog cover, skill pack banner) | `cover` (21:8) | `avatar` (1:1) | `og_image` (1.91:1, 1200×630; OG/Twitter image) | `favicon` (1:1), ratio hint only. Call it FIRST whenever the operator wants their own image and gave no public URL and attached none. An image attached in chat goes to `upload_media(base64_data=…)` first; the box only when it is still too large (> ~3 MB after shrinking) or unreadable, after telling the operator why, with `reason='attachment'` (enum, the only value): the box shows a fixed notice that the attached image could not be sent directly (Claude Desktop / claude.ai usually do not expose chat attachments, so most end up here). Clients without MCP Apps get fallback text: use `upload_media`.
- `upload_media_from_widget(filename, base64_data)` — app-only (`_meta.ui.visibility=["app"]`): called by the upload box, hidden from the model. Never call it.
- `delete_media(asset_id)` ⚠.

## Expert profile (core)
_Draft → publish, optimistic `version` (stale → `version_conflict`: re-read and retry). Writes return the admin view: `version`, `draft`, `changed_sections`, `published_at`, `agent`, `strength {done,total,percent,next[]}`, `counts {placeholders, waiting_reply}`, `about_url`._
- `get_expert_profile()` — current draft (created empty on first call).
- `update_expert_profile(version, identity?, stats?, about?, expertise?, journey?, credentials?, social?, reviews?, health?, layout?)` — each sent section REPLACES the stored one; omitted ones are kept.
  - `identity`: `display_name` ≤40 (empty = brand name), `headline` ≤40, `working_since` (year), `role_badge` ≤24, `cover {media_id, focal_x, focal_y}`, `avatar {mode 'photo'|'face', media_id, face, ring 'brand'|'green'|'orange'|'ink'}`. Images = media-library ids, pre-cropped by you: cover 21:8 (1680×640), avatar 1:1 (800×800); `url`, `crop`, `original_media_id` are server-managed. Operator's own photo → `open_media_uploader(purpose='cover'|'avatar')` first.
  - `stats`: `show_rating`, `show_members`, `show_products`, `show_skills`, `hide_below` (0–1000).
  - `about`: `bio` ≤200 plain text, no URLs; `story_eyebrow` ≤40; `story_title` ≤60; `story_html` ≤2000 text chars, tags `p br strong em ul ol li a[href https|mailto]` (others stripped).
  - `expertise`: ≤6 `{name ≤30, color? 'blue'|'green'|'orange'|'red'|'ink'}` (unique names; no color = auto).
  - `journey`: `eyebrow`, `title`, ≤8 `milestones {year, text ≤90}`.
  - `credentials`: ≤12 `{id (uuid, keep existing), name ≤120, issuer, year?, visible}`; template text in `[…]` brackets counts as a placeholder (see `counts.placeholders`).
  - `social`: `links [{platform 'facebook'|'youtube'|'instagram'|'tiktok'|'zalo'|'website', url (https), visible}]`, `empty_mode 'hide'|'coming_soon'`.
  - `reviews`: `default_sort 'newest'|'helpful'`, `show_tab`, `show_breakdown`.
  - `health`: `note` ≤240, `show_on_products`.
  - `layout`: `main_blocks [{key 'story'|'expertise'|'journey'|'credentials'|'social'|'featured_reviews'|'rating_summary', visible}]` (order = display order), `default_tab 'about'|'reviews'`.
- `publish_expert_profile(version)` ⚠ — draft goes live on `/about`.
- `discard_expert_profile_draft(version)` ⚠ — draft := published (or defaults).
- `update_expert_profile_agent_settings(share?, include_credentials?, include_health_note?)` — live at once; what learners' AI agents may read.

## Site Agent copy (core)
_The text of the "ask the expert's Agent" blocks on the public site: Home Agent block, Home featured slide, the `/agent` page, the course-page Agent card. Live at once, no draft; reset = default copy. The per-lesson Agent tab is `agent_tab` on `update_lesson`, not here._
- `get_agent_content()` — `{effective, overrides, tokens, limits, home_url, agent_url}`. `effective` = every field (default or customised) with text still holding `{name}`-style tokens: edit templates, never filled text. `overrides` = only what the owner changed (fresh site: `{version: 1}`); it is the shape `update_agent_content` takes.
- `update_agent_content(patch)` — `patch` is merged into the stored overrides: objects merge key by key, a **list replaces the whole list** (send every item), `null` **resets** a field / list / section / whole case to the default. Same validation as the admin editor: a bad field fails with its path and nothing is saved.
  - `home`: `eyebrow` ≤40, `title` ≤120, `desc` ≤300, `connect` ≤40, `input` ≤300, `turns` 1–5 × `{question ≤200, tool ≤120, toolResult ≤40, answer ≤600, source ≤120, chip? ≤60}`.
  - `featured`: `title`, `desc`, `ctaConnect`, `ctaOpen`.
  - `page`: `hero {eyebrow, title, lead, free, time, noInstall}`, `steps {eyebrow, title, zero|pick|link|try {title, text ≤300}}`, `tryQuestions` 1–5 × ≤200, `cases {title, lead, note, items}`, `faq {eyebrow, title, items 0–10 × {q ≤200, a ≤600}}` (empty `items` hides the FAQ).
  - `page.cases.items` is keyed by case id; each takes `hidden` (true hides it), `title`, `turns` 1–3 and a `result` (no `kind` key, the kind is fixed): `case-lo-trinh` plan {title, `days` 7 × {day ≤40, morning, afternoon, evening ≤300}, `changedDay` (one of the days), `changedNote` ≤120}; `case-doi-cach-lam` swap {title, `items` 1–12 × {from, to, why ≤300, amount ≤40}, note}; `case-theo-doi-tien-do` chart {title, unit, `target` 1–999, `items` 7 × {day, value 0–999}}; `case-checklist-chuan-bi` checklist {title, `items` 1–12 × {group ≤120, text ≤300}}.
  - `course`: `eyebrow`, `title`, `lead`, `connect`, `chip`, `turn {question, answer}`.
  - Tokens: `{name}` (the expert's name) anywhere; `{agent}` only in `page.steps.link.text` / `page.steps.try.text`; `{lesson}`, `{course}` only in `course.turn.question` / `course.turn.answer`. Any other `{word}` is rejected. Whole document ≤ 32 KB.
  - Examples: `{"home": {"title": "Hỏi {name} về yoga"}}` · `{"home": {"title": null}}` (reset) · `{"page": {"cases": {"items": {"case-lo-trinh": null}}}}` (reset one case).

## Reviews (core)
_Live writes. Items: `id, target {type,id,title,url}, rating, body, photos, author {name, email}, reply, status, featured_position, helpful_count, created_at`._
- `list_reviews(filter? 'all'|'no_reply'|'pinned'|'hidden', target_type? 'course', target_id?, page?, page_size? ≤50)` — also `total`, `counts`, `featured`.
- `reply_to_review(review_id, body)` — create/replace the expert reply (plain text ≤1000).
- `delete_review_reply(review_id)` ⚠.
- `pin_review(review_id, pinned)` — published 4–5★ with text only (`not_pinnable`), max 3 (`featured_full`).
- `set_review_visibility(review_id, status 'hidden'|'published')` — hiding is ⚠ and unpins.

## Blog
_Needs the Blog app. Same rules as the admin Blog screens; post JSON = `id, slug, title, subtitle, cover_url, topic, tags, access, offer_product_ids, quick_answer, content_html, faq, seo_title, seo_description, status, effective_status 'draft'|'scheduled'|'published', published_at, hidden, deleted_at, comments_enabled, toc_enabled, agent_knowledge, agent_quote, external_ai, related_mode, related_post_ids, word_count, reading_minutes` (no editor JSON)._
- `list_blog_posts(status? 'all'|'draft'|'scheduled'|'published', q?, topic?, limit? ≤100, offset?)` — cards + `total`, `topics`, `status_counts`; `q` ignores accents.
- `get_blog_post(post_id)` — full post incl. `content_html`.
- `create_blog_post(title, content_html, action? 'save_draft'|'publish'|'schedule', publish_at?, subtitle?, slug?, cover_url?, topic?, tags? ≤8, access? 'public'|'members'|'paid', offer_product_ids?, quick_answer? ≤320, faq? [{q,a}], seo_title?, seo_description?, comments_enabled?, toc_enabled?, agent_knowledge?, agent_quote?, external_ai?, related_mode? 'auto'|'manual', related_post_ids?)` — body HTML is sanitized (no scripts); `slug` is automatic when empty; `access` defaults to the Blog setting. Publishing needs a 3+ character title and a body; `paid` needs `offer_product_ids` (`paid_needs_offer`); `schedule` needs a future `publish_at` (`publish_at_required` / `publish_at_past`). `cover_url` 16:9 (1280×720); own image → `open_media_uploader(purpose='banner')`.
- `update_blog_post(post_id, …same fields…)` — only sent fields change (`tags: []` clears); status and publish date stay.
- `publish_blog_post(post_id, publish_at?)` — live now, or scheduled when `publish_at` is given; an already public post keeps its date.
- `unpublish_blog_post(post_id)` — back to draft, publish date cleared.
- `set_blog_post_hidden(post_id, hidden)` — hide / show without changing the status.
- `delete_blog_post(post_id)` ⚠ — soft delete; `restore_blog_post(post_id)` brings it back (slug may get a `-2` suffix).
- `get_blog_settings()`, `update_blog_settings(default_access?, comment_policy? 'on'|'review'|'off', author_box?, related_post_ids?, related_product_ids?, related_skill_pack_ids?)` — related lists ≤3 each and must exist; live at once.
- `get_blog_stats()` — last 30 days: `views, read_ends, read_end_pct, unlock_pct, published, pending, top[]`.
- **Flags:** `agent_knowledge=false` hides a post from learners' AI agents entirely; on, the buyer Skills MCP serves it (`list_posts`, `search_posts`, `get_post`) with the same paywall as the website: a reader who cannot read gets `teaser_text` + unlock offers, never the full text. `agent_quote=true` adds `url` + `citation_allowed=true`; false = background knowledge only. `external_ai` is not used by MCP.

## Analytics & Orders (read-only)
_`get_funnel_analytics` needs Funnels; the order tools (funnel orders and course orders) need Sales._
- `get_funnel_analytics(funnel_id, start_date?, end_date?)` — window capped at 31 days.
- `funnel_orders_summary(…)`, `list_funnel_orders(…, source?)`, `get_funnel_order(order_id)` — product / funnel orders. `source` = `checkout` (bought through a funnel or checkout) | `manual` (recorded by hand: `create_manual_order`, enrolment grants; `grant_note` is set). List items and detail carry `funnel_id`, `funnel_title`, `product_id` and `grant_note` (`PAID` | `SPONSORED` | null); a product order recorded by hand has **no funnel** (`funnel_id` / `funnel_title` are null). Detail also has `manual_note`, `manual_initial_status` (`paid` | `sponsored` = completed when recorded, `pending` = waited for the owner's Confirm; null for checkout orders), `created_by` (`{id, full_name}`) and `computed_amount` (price after vouchers; differs from `amount` when an override was used).
- `list_course_orders(status?, grant_note?, source?, course_id?, q?, date_from?, date_to?, page?, page_size?)` — offset page of course orders `{items, total, page, page_size}`; `status` default `ALL` (same values as below), `grant_note` = `PAID` | `SPONSORED` | `none` (checkout orders) | `real_paid` (revenue orders), `source` as above, `page_size` ≤ 50. `get_course_order(order_id)` — detail with the same manual fields. A product sold without a course is listed by `list_funnel_orders`.
- Order `status` filter (validated; an unknown value is a tool error): `ALL`, `PENDING`, `AWAITING_CONFIRMATION` (manual bank-transfer order the buyer marked as paid, waiting for the owner), `SUCCESS` (default), `REJECTED` (refused by the owner), `CANCELLED`, `EXPIRED`, `FAILED`. `funnel_orders_summary` always aggregates `SUCCESS` orders (`success_count` counts every one, sponsored grants included; `revenue` sums the paid ones; `aov` = revenue / paid orders); use `list_funnel_orders(status="AWAITING_CONFIRMATION")` for the owner's to-confirm worklist. Confirming / rejecting orders is admin-UI only (no MCP tool).

## Manual orders (Sales)
- `create_manual_order(target, target_id, buyer_email, buyer_name?, buyer_phone?, discount_codes?, amount_override?, status?, send_email?, acknowledge_owned?, note?, idempotency_key?, expected_final_amount?, expected_status?)` ⚠ — record a sale or grant by hand for a **course** (`target="course"`) or **any product** (`target="product"`, with or without a funnel; the order is a funnel order without a funnel) when the buyer paid outside the checkout or the owner grants access. Needs the Sales app; the buyer is created when the email has no account.
- **Two steps**, both handled by `run_sensitive`. The first call returns the preview and writes nothing: product, buyer, list price, discount, final amount, order status and warnings. An order that would fail gives the reason (`[code: …]`) and no confirmation code. The confirmation is bound to the previewed price, status and idempotency key: do not pass `idempotency_key`, `expected_final_amount` or `expected_status` yourself. On confirm the server re-quotes; a changed price or status is refused with the fresh numbers (nothing written), so preview again. A failed confirm creates no second order.
- `status`: `paid` (default; completes now: access granted, receipt sent, counted as revenue) | `pending` (saved only; no access and no email until the owner confirms the payment in Admin › Orders, there is no MCP tool for that) | `sponsored` (free grant, 0, not revenue; codes ignored). `discount_codes` are strict: an invalid, out-of-scope or exhausted code blocks the order (`[code: manual_order_discount_invalid]`, 422, with the rejected codes); the Discounts app must be on. `amount_override` (VND ≥ 0) needs a `note` (≤ 1000 chars, `[code: manual_order_note_required]`, 422); a paid order cannot be 0 unless the price is already 0 (`[code: manual_order_zero_paid_use_sponsored]`, use `sponsored`). `send_email=false` skips the receipt / fulfilment / gift mails; a **brand-new buyer of a product that grants access (a course, or a product with a course / skill pack / ebook) always gets the account info email** with a temporary password (warning `new_account_email_forced`); an external product (no deliverable) creates no account and has no such warning and the tool never returns any password. Mails are sent synchronously after the order is saved, so the call can take a few seconds; a mail failure never fails the order.
- Warnings: `already_owned` (+ `order_code` of the order that granted the access when there is one; the buyer already has it: the confirm needs `acknowledge_owned=true` after the operator agrees, otherwise `[code: manual_order_ack_required]`, 409), `open_order_exists` (+ `order_code`; the buyer has another open order, left untouched), `new_account_email_forced`, and on the result `completion_failed` (order saved as PENDING; the owner confirms it in the admin). Other errors: `[code: manual_order_target_not_found]` (404), `[code: plan_limit_reached]` (409, paid-students quota, also for pending). Never retry blindly: explain to the operator. Result: `{confirmed, order_kind: "course"|"funnel", order_id, order_code, status, final_amount, replayed, warnings[], idempotency_key}`. Read it back with `get_course_order` / `get_funnel_order` (`order_kind`).

## Capture token
- `get_capture_token(funnel_id)` — current token (generated if absent).
- `rotate_capture_token(funnel_id)` ⚠ — old token stops working immediately.

## Lucky draw
- `list_lucky_events(funnel_id?)` — events with participant/winner counts.
- `get_lucky_event(event_id)` — full event incl. form schema.
- `create_lucky_event(funnel_id, title, slug?, form_schema?, name_field_key?, success_config?, display_config?)` — starts `draft`; `form_schema` is a list of field dicts; one short_text field is the display name. A form field's `image_url` is an https image URL; own image → `open_media_uploader`.
- `update_lucky_event(event_id, …)` — re-validates the form schema.
- `set_lucky_event_status(event_id, action)` — `open` / `lock` registration.
- `delete_lucky_event(event_id)` ⚠ — removes prizes/participants/winners too.
- `get_lucky_token(event_id)`, `rotate_lucky_token(event_id)` ⚠ — public registration token.
- `list_lucky_prizes(event_id)`, `create_lucky_prize(event_id, name, quantity?, sort_order?)`, `update_lucky_prize(event_id, prize_id, …)`, `delete_lucky_prize(event_id, prize_id)` ⚠.
- `list_lucky_participants(event_id)`, `add_lucky_participant(event_id, display_name, phone?, answers?)`, `remove_lucky_participant(event_id, participant_id)` ⚠.
- `spin_lucky_prize(event_id, prize_id)` ⚠ — live draw; returns winner (id, display_name, phone, email, prize, spin_order). Undo with `discard_lucky_winner`.
- `list_lucky_winners(event_id)` — winners incl. id, phone, email (derived from participant; empty when not collected).
- `discard_lucky_winner(event_id, winner_id)` ⚠ — discard a winner (e.g. absent), removes the participant and frees the prize to redraw.

## Zalo Automation
Needs the Zalo Automation app (which needs Sales). Times in arguments are the workspace's local time `YYYY-MM-DDTHH:mm`; returned times are UTC. Messages ≤ 4000 chars, may use `{{event_name}}`, `{{event_time}}`, `{{event_date}}`; `media_urls` ≤ 5 media-library URLs; 1–20 groups per event.
- `zalo_connection_status()` — `connected` | `disconnected` | `unknown`, Zalo account name, last heartbeat, failure message.
- `list_zalo_groups()` — cached groups (`group_id`, `name`, `member_count`); `refresh_zalo_groups()` reloads them from n8n (at most once every 30 s).
- `list_zalo_events(status?, q?)` — newest first, with `reminder_counts` per status; `status` = `draft` | `scheduled` | `cancelled`.
- `get_zalo_event(event_id)` — event + all reminders (`id`, `reminder_key`, `reminder_kind`, `send_at_utc`, `status`, `message`, `media_urls`, `error_message`).
- `create_zalo_event(name, event_at, group_ids, default_reminder_keys?)` — creates draft preset reminders with default texts. `default_reminder_keys` omitted = all 8 (`T_MINUS_1D`, `T_MINUS_12H`, `T_MINUS_3H`, `T_MINUS_1H`, `T_MINUS_15M`, `T_MINUS_5M`, `AT_TIME`, `T_PLUS_5M`); `[]` = none; a subset = only those. Presets already in the past are skipped. Nothing is sent yet.
- `add_zalo_default_reminders(event_id, reminder_keys)` — adds missing preset drafts (1–8 keys). Per-key `{reminder_key, ok, error, job}`: `zalo_automation_reminder_exists` (that preset already has a non-cancelled reminder; a cancelled one does not block) or `zalo_automation_send_at_in_past`. A cancelled event is refused (`zalo_automation_event_cancelled`).
- `update_zalo_event(event_id, name?, event_at?, group_ids?)` — a new `event_at` moves unsent preset reminders (scheduled ones are re-registered); returns `rescheduled` and `left_draft_past`.
- `cancel_zalo_event(event_id)` ⚠ — cancels the event and every unsent reminder.
- `delete_zalo_event(event_id)` ⚠ — permanent; refused while a reminder is scheduled (cancel first).
- `add_zalo_reminders(event_id, reminders)` — custom draft reminders `[{reminder_name, send_at, message, media_urls?}]`.
- `update_zalo_reminder(job_id, message?, media_urls?, reminder_name?, send_at?)` — `reminder_name` / `send_at` for custom reminders only; a scheduled reminder whose time changes comes back as a replacement reminder with a new id.
- `register_zalo_reminders(job_ids)` ⚠ — schedules draft/failed reminders for real sending; per-reminder `{id, ok, error}`.
- `cancel_zalo_reminders(job_ids)` ⚠ — cancels draft/scheduled reminders; per-reminder `{id, ok, error}`. Cancelled is final for every reminder (preset or custom): it cannot be edited, scheduled or sent again (`zalo_automation_reminder_cancelled`); it can only be viewed or deleted.
- `delete_zalo_reminder(job_id)` ⚠ — permanent; allowed for any cancelled reminder, or a custom draft/failed one. Scheduled and sent reminders cannot be deleted (cancel first).
- `send_zalo_reminder_now(job_id, message?, media_urls?)` ⚠ — sends now to the event's groups; the old schedule is cancelled (no double send) and a new reminder is returned: check its `status` / `error_message`.
- `send_zalo_test_message(event_id, group_id, message, media_urls?)` ⚠ — one real message to ONE group; reminders are not changed.
- Errors end with `[code: …]` (e.g. `zalo_automation_not_connected`, `zalo_automation_n8n_unavailable`, `zalo_automation_job_in_flight`, `zalo_automation_refresh_cooldown`): explain them to the operator, never retry in a loop.

## Gifts
Gift packages (perks + external links) delivered three ways: **automations** (auto-grant on a
funnel trigger), **campaigns** (one-off send to a targeted audience) and **direct grants** (existing accounts, no email). A grant ledger makes
every delivery once-per-recipient; resends re-send the email only, never re-grant perks.
Email gate: campaign, automation and gift delivery emails require a verified sending domain (Email → Sending). Without it these return code `email_sending_not_connected` (409): `send_gift_campaign`, `retry_gift_campaign`, `resend_gift_grant`, `bulk_retry_gift_grants`, `create_gift_automation` / `update_gift_automation` (only when the result is active), `test_send_gift_email`. A grant made while the domain is not verified keeps its perks; its email is `skipped` (`email_not_connected`) and is not auto-retried, so resend it once the domain is verified. `test_send_gift_email` can also return `[code: recipient_suppressed]` (422) or `[code: daily_limit_reached]` (429, platform daily cap). `test_send_gift_account_email` (login email) is not gated and falls back to the platform sender, but can return the same 422/429 codes.

Packages + email composing:
- `list_gifts(include_archived?)`, `get_gift(gift_id)`.
- `create_gift(name, description?, internal_config?, external_items?)` — `internal_config` = `{course_ids, skill_pack_ids}` (`course_ids` = list of course ids to enroll the recipient into as an active student; `skill_pack_ids` = list of skill pack ids to grant ownership of, reachable via the recipient's skills dashboard and linked in the gift email via `{{skills_dashboard_url}}`; either alone still creates their account); `external_items` = list of `{label, url, description?}`. A gift needs ≥1 internal perk or 1 external item.
- `update_gift(gift_id, …, is_archived?)`, `archive_gift(gift_id)` ⚠ — soft-archive (ledger kept); restore via `update_gift(is_archived=false)`.
- `preview_gift_email(gift_ids, email_subject?, email_html?)` / `test_send_gift_email(to_email, gift_ids, …)` — delivery email; tokens `{{recipient_name}}`, `{{brand_name}}` (store/brand name from Settings › Brand), `{{access_token}}` (raw login token — append `?token=` to any route to auto-login, e.g. a gifted course `.../courses-page/<slug>?token={{access_token}}`). The URL tokens are URL only — wrap each in your own `<a>` button; each is empty unless the gift grants that perk / creates an account.
- `preview_gift_account_email(email_subject?, email_html?)` / `test_send_gift_account_email(to_email, …)` — DEPRECATED, no longer sent: a brand-new account now gets the `learner_account_created` email (edit it via `save_notification_email_draft`), and per-gift `account_email_*` fields are ignored. Legacy preview only; tokens `{{recipient_name}}`, `{{login_email}}`, `{{set_password_url}}` (one-time link where the recipient sets their own password, valid 7 days — URL only, wrap in your own `<a>` button; no password is ever emailed, and a legacy `{{password}}` in an old template renders this link), `{{login_url}}` (magic-login URL — wrap in your own `<a>` button). Blank → default template.

Automations (mechanism 1):
- `list_gift_automations()`, `get_gift_automation(automation_id)`.
- `create_gift_automation(trigger_status, gift_ids?, funnel_id?, is_active?, max_total_grants?, email_*?, account_email_*?)` — `funnel_id` null = all funnels. ⚠ non-`purchased` triggers grant paid perks to unpaid leads.
- `update_gift_automation(automation_id, …)`, `delete_gift_automation(automation_id)` ⚠.

Campaigns (mechanism 2) — lifecycle create → preview → confirm → send:
- `list_gift_campaigns()`, `get_gift_campaign(campaign_id)`.
- `create_gift_campaign(name, gift_ids?, email_*?, account_email_*?, audience_config?, scheduled_at?)`, `update_gift_campaign(campaign_id, …)` (draft only).
- `preview_gift_audience(campaign_id? | gift_ids? + audience_config?)` — recipient breakdown `{matched, already_granted, will_receive, sample}`. `audience_config.source` = `funnel` (default: lead filters) or `email_list` (send ONLY to `include_emails`; every filter, order, offset and limit is ignored; no leads are created; `exclude_emails` and `exclude_already_granted` still apply). `include_emails` (max 2000, trimmed + lower-cased, deduped, invalid dropped) always receive the gift, even outside `offset`/`limit`.
- `confirm_gift_campaign(campaign_id)` — freeze recipient snapshot into send jobs.
- `send_gift_campaign(campaign_id, scheduled_at?)` — send now or schedule (ISO with +07:00).
- `cancel_gift_campaign(campaign_id)`, `retry_gift_campaign(campaign_id)`, `gift_campaign_stats(campaign_id, failed_page?, failed_size?)`.
- `delete_gift_campaign(campaign_id)` ⚠.

Direct grant (mechanism 3) — existing accounts only, right away, no recipient email:
- `grant_gift_directly(gift_id, emails? | course_id? | user_ids?)` ⚠ — exactly one recipient source; `course_id` = everyone with access to that course now. Never creates accounts: addresses without one come back in `unknown_emails`; offer a gift campaign for them. People who already have the gift are skipped. Priced courses in the gift count toward `paid_students`. Max 500 people per call: `remaining` > 0 → call again with the same arguments. Returns `{granted, already_granted, failed, not_found, unknown_emails, remaining}`. Errors: `gift_archived`, `gift_nothing_to_grant` (409).

Grant tracking / audit:
- `list_gift_grants(page?, size?, gift_id?, funnel_id?, source_type?, email_status?, email?, content?, new_account_created?, date_from?, date_to?)`, `gift_grant_stats(…same filters…)`, `gift_grant_detail(grant_id)`. `source_type` = `auto` | `campaign` | `manual` (direct grant); `email_status` = `sent` | `pending` | `failed` | `skipped`.
- `resend_gift_grant(grant_id)`, `bulk_retry_gift_grants(…filters…)` — re-send failed emails only. A gift granted without an email cannot be resent (`[code: gift_grant_has_no_email]`, 409).

## Preview
- `get_landing_preview(funnel_id)` — returns the admin `preview_url` (open in browser) and a
  draft snapshot; use before publishing. Does not change publish status.

## Courses
- `list_courses(status?, category_id?)`, `get_course(course_id)` (returns `includes` as `{icon, text}` objects, `outcomes`, `faqs`, `gallery_urls`, `sale_ends_at`, `sale_active`, `auto_discount`). `auto_discount` = `{code, discount_type, discount_value, ends_at, final_price}`: the price after the course's auto-apply code, on top of the sale price (equals the checkout total when no other code is typed); `null` when no default code applies now (none set, inactive, expired, used up, Discounts app off, free course, an `invite_only` course (its codes are paused while the flag is on and apply again when it is off), or the course card routes to a funnel: the funnel checkout uses the funnel's own default). `list_courses` rows carry it too.
- `create_course(title, level, slug?, category_id?, thumbnail_url?, description?, short_description?, …, sale_price?, discount_percent?)` — starts `draft`. To sell it, set it as a product's deliverable.
- `update_course(course_id, …subset…, includes?, outcomes?, faqs?, gallery_urls?, sale_ends_at?, lesson_agent_tab_enabled?, invite_only?)` — does NOT change status; use `publish_course`/`set_course_status`. Expert-page content: `includes` = list of ≤10 `{icon, text}` (icon one of `check`, `circle-play`, `file-text`, `users`, `plug-zap`, `infinity`, `list-checks`, `crown`, `refresh-cw`, `headphones`; a plain string = `check` icon; text ≤160 chars), `outcomes` = list of ≤10 strings (≤160 chars each), `faqs` = list of ≤12 `{q (≤200), a (≤1000)}`, `gallery_urls` = ≤6 http(s) URLs, `sale_ends_at` = ISO datetime (requires `discount_percent>0` and `sale_price>0`; after it the course is charged `original_price`). Lists are trimmed, blanks dropped, `[]` clears; `discount_percent=0` clears `sale_ends_at`. `invite_only` (bool, omit = unchanged) marks the course invite-only (internal, not for sale): the saved price is kept and the site shows the list price struck with "Miễn phí"; the course's discount codes are paused while it is on; every self-purchase or self-enrol is refused with 409 `course_invite_only`; access comes only from admin add, gifts or `enroll_course_leads`. Toggling never changes existing enrollments and pending orders still complete. `get_course` returns `invite_only`.
- `delete_course(course_id, force?)` ⚠ — permanent. Blocked if learners are enrolled (`deliverable_has_learners` — archive instead, no override). Blocked while a published funnel sells it (`deliverable_on_sale`) unless `force=true`, which also switches those products to external.

## Course categories
- `list_course_categories()`.
- `create_course_category(name, slug?, description?, parent_id?)`, `update_course_category(category_id, …)`.
- `delete_course_category(category_id)` ⚠ — fails if any course still uses it.

## Course publish + status
- `get_course_publish_readiness(course_id)` — checklist (course detail, curriculum, payment), each item `status` = `complete`|`warning`|`blocked`, + `can_publish` (false only when an item is `blocked`) + `draft_lesson_count` (lessons publishing will auto-promote; a quiz lesson without questions is not counted). A paid course with no payment account is a `warning` (action route `/admin/sales/payment-accounts`), not a blocker.
- `publish_course(course_id)` ⚠ — gated by readiness; raises a tool error listing the `blocked` items if not ready. Cascades to draft lessons (a quiz lesson with no questions stays draft). Returns the course plus `warnings[]` (`"label: message"` per `warning` item, `[]` when none): a paid course with no payment account publishes but shows as "Coming soon" until a payment account (SePay or manual bank transfer) is set up — tell the operator and offer to set it up at `/admin/sales/payment-accounts`.
- `set_course_status(course_id, status_value)` ⚠ — `draft`/`archived` only (use `publish_course` to publish). Archiving keeps learners' access but does NOT stop funnel sales; unpublish the funnels that still sell the course to stop selling.

## Course curriculum
- `get_curriculum(course_id)` — sections + lessons + materials (each material carries `kind`: `file` = stored in course storage, `link` = external link). A video lesson's source: `metadata.video_source.type == "embed"` → embed code in `metadata.video_source.embed.iframe_html`; otherwise `youtube_url`.
- `create_course_section(course_id, title, description?, sort_order?)`, `update_course_section(section_id, …)`, `delete_course_section(section_id)` ⚠.
- `create_lesson(section_id, title, lesson_type, lesson_status?, youtube_url?, video_embed_html?, pdf_url?, banner_url?, quiz?, transcript_text?, agent_tab?, …)` — type: `text_lesson`|`pdf_lesson`|`video_lesson`|`quiz_lesson`; media via URL / embed code. `pdf_url` may be any public https PDF: a URL outside our storage is downloaded (real PDF, ≤ 15 MB; a Google Drive viewer page is refused, use a direct file link), copied into the course storage and `pdf_file_name`/`pdf_file_size` are filled when empty. A failed download is reported as `Could not import pdf_url (<reason>)` with reason `unsafe_url` | `bad_content_type` | `too_large` | `fetch_failed`.
- `update_lesson(lesson_id, …subset…, video_embed_html?, quiz?, transcript_text?, agent_tab?)` (same `pdf_url` import), `delete_lesson(lesson_id)` ⚠.
- `agent_tab` (create_lesson / update_lesson): the lesson's "Learn with AI Agent" tab on the learner page, on by default with built-in copy. `{enabled?: bool, q_label?, q_help?, q_placeholder?, ask_default?, paste_help?}`: plain text; `q_label` / `q_placeholder` / `ask_default` ≤200 chars, `q_help` / `paste_help` ≤300; blank or missing = default; `ask_default` = the question used when the learner types nothing. `{"enabled": false}` hides the tab in that lesson; `{}` resets to the defaults. Passing it replaces the whole `agent_tab` object; other `metadata` keys (quiz…) are kept. Stored as `metadata.agent_tab` (shown by `get_curriculum`). Course-wide switch: `update_course(course_id, lesson_agent_tab_enabled=false)` hides the tab in every lesson (lesson settings are kept; `true` shows it again), readable as `metadata.agent_tab.enabled` on `get_course`.
- `transcript_text` (create/update): lesson transcript, max 200000 chars, `""` clears it; read by the learner's AI agent, never echoed back (responses show `has_transcript`). SRT / VTT with timestamps is stored as sent (keep them for video lessons; the admin upload turns a cue into `[hh:mm:ss] text`).
- `get_lesson_transcript(lesson_id, transcript_offset=0)` — read a lesson's transcript (any status): `{lesson_id, title, has_transcript, transcript, transcript_total_chars, transcript_next_offset}`; at most 40000 chars per call, call again with `transcript_offset=transcript_next_offset` until it is `null`.
- **Lesson banner (`banner_url`):** 16:9, 1280×720 px JPEG (minimum 640×360). Thumbnails crop to 16:9 (centre), so keep the subject in the middle. Existing banners are not changed; use `list_media` `width`/`height` to check a source image. Not for downloadable files: use the material tools below.
- Lesson materials (the lesson's files tab; max 50 per lesson, 15 MB each): `add_lesson_material(lesson_id, file_name, url? | base64_data?, as_link?)` — pass exactly one of `url` (public https) or `base64_data`; default copies the file into the course storage (a web page such as a Drive viewer is refused); `as_link=true` (with `url`) stores an external link that is never downloaded. Returns `{id, kind, file_url, file_name, file_size, mime_type, sort_order}`. `delete_lesson_material(material_id)` ⚠ (removes the stored file too). `reorder_lesson_materials(lesson_id, ids)` — `ids` lists EVERY material id of the lesson once, in the new order.
- Video lessons play from ONE source: `youtube_url` (YouTube only; any other link → "Invalid YouTube URL") OR `video_embed_html` for Bunny, Mux, Vimeo… = the provider's `<iframe …>` embed code or its https player URL (e.g. `https://player.mux.com/<playback-id>`). Stored as `metadata.video_source = {version: 1, type: "embed", embed: {iframe_html}}` with `youtube_url` empty (same as the admin "Embed code" source); only the iframe's https `src`, `title`, `allow`, `allowfullscreen`, `referrerpolicy` are kept; no iframe / several iframes / non-https src → 422. On `update_lesson`, `video_embed_html` switches to embed and clears `youtube_url`; a non-empty `youtube_url` switches back and drops `metadata.video_source`; other `metadata` keys are kept.
- Lesson `content_html` / `short_description_html` accept any embed code: an `<iframe>` from ANY host with an https `src` (keeps `src, style, width, height, title, allow, allowfullscreen, frameborder, loading, referrerpolicy, sandbox, class, id`) and provider `<script>` embeds (Wistia, Tally, Calendly, Twitter…; script `src` must be https) that run on the learner page as pasted. Wrap each snippet in `<div data-lesson-embed>…</div>` so the admin editor keeps it as one block. Stripped on save: `on*` handlers, `javascript:`/`data:` URLs, `<style>` blocks, unsafe inline CSS (`url()`, `expression()`, `position: fixed`).
- Quiz lessons (`lesson_type="quiz_lesson"`): pass `quiz` = `{intro?, mins (1-60), pass_score?, questions[≤30]}`; `pass_score` (0-100, default 70) = percent of graded questions needed to pass (learner sees "Đạt / Chưa đạt"; for the certificate a quiz needs the stricter of this and the course `min_quiz_score`). Question `type` is one of `single` `{q, options[2-6], answer: int index, context?, why?}`, `multi` `{q, options[2-6], answer: [int indexes, unique], why?}`, `tf` `{q, answer: bool, why?}`, `order` `{q, items[2-8] written in the CORRECT order (the player shuffles), why?}`, `scale` `{q, labels[exactly 5], why?}` (self-assessment, no right answer, not graded). A bad document (answer index out of range, wrong option/label count) is rejected with a 422 naming the field path. A quiz lesson needs ≥1 question to be published: publishing the course skips empty quiz lessons (they stay draft). `update_lesson` with `quiz` replaces the whole quiz document and keeps other `metadata` keys. Learners' answers are graded in the browser and stored per learner; grading data is only sent for lessons the learner can open.
- Lessons carry `published_at` (first publish time, never cleared); the learner site marks lessons published in the last 30 days as "Mới" (new) for learners who enrolled before they were published.

## Course certificates
_Needs Courses. Mirrors admin course Settings › Certificate._
- `get_course_certificate_settings(course_id)` → `{enabled, rule, min_quiz_score, template, lang, signer_name, signer_role}`. A course that never saved any returns the defaults (`enabled=false`, `rule='lessons_and_quizzes'`, `template='classic'`, `lang='vi'`, no signer).
- `update_course_certificate_settings(course_id, enabled?, rule?, min_quiz_score?, template?, lang?, signer_name?, signer_role?)` — partial update, omitted fields keep their value; returns the saved settings. Sends nothing. Values: `rule` `lessons` (finish every non-quiz lesson) | `lessons_and_quizzes` (also every graded quiz at ≥ the stricter of its own `pass_score` and `min_quiz_score`, so a quiz shown "Chưa đạt" never counts; scale-only quizzes don't count); `min_quiz_score` 50|60|70|80|90 (floor); `template` `classic`|`minimal`|`pixel`|`seal`|`night`; `lang` (text printed on the certificate) `vi`|`en`; `signer_name` / `signer_role` ≤120 chars, `""` clears. An invalid value is a tool error and nothing is saved.
- Issuing: one certificate per learner per course, code `LC-<year>-<5 digits>`, issued the first time an eligible learner with full access (not a preview seat) opens the certificate tab/page (`/courses-page/<slug>/certificate`); learners download it as PNG/PDF. Template and `lang` are frozen at issue; signer text follows the current settings. Settings changes never re-issue or revoke a certificate; `enabled=false` hides issued ones (records kept). No MCP tool lists or issues individual certificates.

## Course students & enrollment
- `list_course_students(course_id, page?, page_size?, email?)` — read-only; current students (buyers) with learning progress; `email` is a substring filter.
- `enroll_course_students(course_id, students, grant_note?)` ⚠ — bulk-enroll by email; `students` = list of `{email, name?, phone?}`. Creates a learner account when missing (it gets the `learner_account_created` email with a temporary password, even when `send_email` is false), grants active access (idempotent), sends onboarding email. Returns a summary + per-email results (`created_account` | `enrolled` | `already_enrolled` | `failed`, plus optional `warning` / `open_order_code`). **`grant_note` (`PAID` | `SPONSORED`) is REQUIRED for a normal course** (missing -> `[code: grant_note_required]`, 422, nothing written; ask the operator which one): every newly granted email also gets ONE `SUCCESS` order (`PAID` = current course price, `SPONSORED` = 0, so it is not revenue). Ignored for internal courses (always sponsored). Already-active students get no order and no new order is made when the email already has a `SUCCESS` order for the course. A result item with `warning: open_order_exists` + `open_order_code` means the buyer still has an open pending order, left untouched (the owner may cancel it).
- `preview_course_lead_audience(course_id, funnel_ids, statuses)` — read-only; preview leads across multiple funnels + statuses (`subscribed`|`lead`|`purchased`) that would be enrolled — each with email, funnel, `has_account`, `already_enrolled`. Creates/sends nothing.
- `enroll_course_leads(course_id, funnel_ids, statuses, grant_note?)` ⚠ — enroll matching leads (skips already-enrolled) from the given funnels/statuses; same account-resolution + onboarding-email + `grant_note` / order behavior as `enroll_course_students` (`grant_note` required for a normal course). Capped at 500. Preview first with `preview_course_lead_audience`.
- `unenroll_course_student(course_id, user_id)` ⚠ — soft-drop a student from the course (keeps history, sends no email); idempotent, returns state `dropped` | `already_dropped` | `not_enrolled`.

## Skill packs (standalone catalog)
A product sells ONE **SkillPack** when `deliverable_type="skill_pack"`; one pack can be sold by many products. A SkillPack is a standalone, reusable catalog entity
(title/description/banner + one connected **private GitHub repo**); the same pack can
be sold by many products. Admin connects a pack's repo through a **GitHub App installation** (read-only, repo-scoped
short-lived tokens; no secret stored) and **syncs** an item manifest; a purchase records a
a `SkillPackGrant` for that pack, unlocking the WHOLE pack. Buyers browse/download
items from their authenticated learner dashboard — NOT the funnel landing. An "item" =
a repo folder containing a `SKILL.md` (content) or a `.zip` (zip); files > 100 MB are
flagged unservable.

**Catalog** (independent of any funnel):
- `list_skill_packs(status?)` — read-only; catalog packs newest-first.
- `get_skill_pack(skill_pack_id)` — read-only; metadata + non-secret repo connection (provider, repo, ref, root_path, connected, synced sha/time, items_count). Never returns credentials.
- `create_skill_pack(title, description?, banner_url?, status?)` — creates an empty pack, not sold by any product yet. `banner_url` 16:9 (1280×720); own image → `open_media_uploader(purpose='banner')`.
- `update_skill_pack(skill_pack_id, title?, description?, banner_url?, status?)` — `status='archived'` keeps buyers' access but does NOT stop funnel sales; unpublish the funnels that still sell the pack to stop selling.
- `delete_skill_pack(skill_pack_id, force?)` ⚠ — blocked if any buyer owns it (`deliverable_has_learners` — archive instead, no override); blocked while a published funnel sells it (`deliverable_on_sale`) unless `force=true`, which also switches those products to external.
- `list_github_installations(include_repos?)` — read-only; GitHub accounts connected to the workspace: `{installation_id, account_login, account_type, status, repos_count, repos_synced_at, packs_using, repos?}`; `include_repos=true` adds the allowed `full_name` list. MCP cannot install or refresh access: the admin connects GitHub once in **Settings › GitHub accounts** (browser). A repo missing from the list → admin uses "Refresh repository access" there.
- `connect_skill_pack_repo(skill_pack_id, installation_id, repo, ref?, root_path?, provider?)` ⚠ — `repo` ('owner/name' or URL) must be in that installation's allowed repos; validates reachability, stores no token. Flow: `list_github_installations(include_repos=true)` → `connect_skill_pack_repo(…)` → `sync_skill_pack`.
- `sync_skill_pack(skill_pack_id)` — walk the repo tree, upsert items (preserve admin overrides, drop stale), record the commit sha. Returns `{total, zip, content, unservable, removed, truncated}`.
- `list_skill_pack_items(skill_pack_id)` — read-only; synced items (id, skill_key, title, kind `zip`|`content`, is_visible, is_servable, sort), incl. hidden/unservable.
- `edit_skill_pack_item(skill_pack_id, item_id, title?, description?, is_visible?, sort?)` — curate a synced item (no repo change).

**Delivery** (buyer-facing; replaces v1's landing + localStorage flow). Buyers see and
open owned packs from their authenticated learner dashboard, gated by session (401) +
a per-pack grant (403) on every call:
`GET /me/skill-packs` (owned packs), `.../skill-packs/{packId}/items`,
`.../items/{itemId}/tree`, `.../items/{itemId}/file?path=`, `.../items/{itemId}/download`
(→ `{url}` short-lived signed URL). The sales landing may additionally show a public,
unauthenticated teaser of the product's pack (list of 0..1; no items, no repo identity):
`GET /public/funnels/{slug}/skill-packs` — the product's pack, only if `active`
(id/title/description/banner_url).

> Exact tool names may vary slightly; list the live tools with the client's tool browser
> if a name does not resolve.
