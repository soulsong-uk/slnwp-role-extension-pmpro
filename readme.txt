=== SLNWP Role Extension for Paid Memberships Pro ===
Contributors:       jainanda
Tags:               paid memberships pro, pmpro, membership, roles, user roles
Requires at least:  6.5
Tested up to:       7.2
Requires PHP:       7.4
Stable tag:         2.2.2
License:            GPLv2 or later
License URI:        https://www.gnu.org/licenses/gpl-2.0.html

An easier way to show or hide PMPro member content: each level provides a WordPress role, ready for your builder's role conditions. Roles stay synced.

== Description ==

Members get a WordPress role for each Paid Memberships Pro level, kept up to date automatically. That makes it easier to show or hide content in page builders, using the role conditions most of them already provide. A bulk re-sync updates existing members after you set or change a level's role.

Requires Paid Memberships Pro, available from paidmembershipspro.com (it is not in the WordPress.org plugin directory).

It replaces the official PMPro Roles add-on and fixes these issues with it:

* Roles were not being updated when a user changed membership level
* Roles were not being removed on cancellation or expiry
* The administrator role was being removed when a membership was cancelled

= What You Can Do With Roles =

* **Show or hide content** in your page builder using role conditions
* **Cover several levels with one role**, so monthly and annual members see the same content
* **Add new levels without re-editing content**: give them an existing role
* **Use roles in other tools**, such as menu visibility and role-based plugin features

= Key Features =

* **WordPress Role dropdown** on each membership level's settings page
* **Shared role slugs** — multiple levels can map to one role (e.g. Gold Monthly, Gold Quarterly, and Gold Annual all → `gold`)
* **Protected roles** — administrator, editor, author, contributor, customer, and subscriber are never removed under any circumstances
* **Admin-safe** — users with admin roles get membership roles correctly assigned AND removed without losing their admin role
* **Conflict detection** — warns if the official PMPro Roles add-on is still active
* **One-click bulk sync** — a single "Run Sync Now" button under Memberships → Role Sync fixes all existing users immediately

= Free vs Pro =

The free version keeps every member's role right automatically, and fixes existing members in one click. Upgrade to Pro to:

* **Give members an initial role (for example, as taster access)**, then move them on automatically to a new role when the start date arrives
* **This also allows you to take a deposit now and start the subscription later**: the first payment secures a member's place, and regular billing begins on the date you choose
* **Bulk-update roles with confidence**: you can preview which users would change roles before anything is saved
* **Skip the manual follow-up**, with a daily check that automatically moves members to their main role if anything gets left out

**[Upgrade to Pro →](https://checkout.freemius.com/plugin/42025/plan/73108/)**

= How It Works =

Each PMPro membership level has a "WordPress Role" dropdown in its settings. Choose the role you want assigned to members of that level. Multiple levels can share the same role — ideal for sites that offer the same membership tier at different payment frequencies (monthly, quarterly, annually).

Roles are automatically synced when:

* A user signs up for a membership
* A user upgrades or downgrades their level
* A membership is cancelled
* A membership expires

= Protected Roles =

The following roles are never removed under any circumstances:

* `administrator`
* `editor`
* `author`
* `contributor`
* `customer` (WooCommerce)
* `subscriber`

Note: protecting a role only stops this plugin from *removing* it — a non-member is still *assigned* the site's default role (usually `subscriber`) as normal. Protection just means that role, once held, can never be stripped again afterwards.

For the same reason, a protected role can't be chosen as a membership level's role: members would keep it after their membership ended. If a level already uses one, the plugin shows a warning naming that level.

You can add additional protected roles via filter:

`add_filter('pmpro_protected_roles', function($roles) {
    $roles[] = 'shop_manager';
    return $roles;
});`

= Requirements =

* WordPress 6.5+
* PHP 7.4+
* Paid Memberships Pro, from paidmembershipspro.com (not in the WordPress.org plugin directory)
* The Multiple Memberships Per User add-on is supported (a member's levels are each evaluated independently)
* The official PMPro Roles add-on must be **deactivated** to avoid conflicts

== Installation ==

1. Upload the `slnwp-role-extension-pmpro` folder to `/wp-content/plugins/`
2. Activate the plugin through the Plugins screen in WordPress
3. Make sure the official PMPro Roles add-on is deactivated
4. Go to **Memberships → Membership Levels** and edit each level to choose its WordPress Role
5. Go to **Memberships → Role Sync** and click **Run Sync Now** to fix all existing users

== Frequently Asked Questions ==

= Do I need the official PMPro Roles add-on installed? =

No — this plugin is a complete replacement. The official add-on must be **deactivated** to avoid conflicts. This plugin will show a warning in the admin if it detects the official add-on is still active.

= Can multiple membership levels share the same role? =

Yes — this is a core feature. If you offer Gold Monthly (Level 1), Gold Quarterly (Level 2), and Gold Annual (Level 3), simply choose the `gold` role for all three levels. Members will be assigned the `gold` role regardless of which payment plan they chose.

= What happens when a membership is cancelled? =

The membership role is removed. If the user has no other active memberships, they are reset to the default WordPress role (usually `subscriber`). Protected roles such as `administrator` are never touched.

= What happens if a user has both an admin role and a membership? =

Both roles are handled correctly. The membership role is assigned and removed as normal, while the admin role is always preserved. This was a key bug in the official add-on that this plugin fixes.

= How do I fix existing users whose roles are out of sync? =

Go to **Memberships → Role Sync** and click **Run Sync Now**. This is safe to run at any time.

= I changed a level's role. Do members lose the old one? =

Only if another level still uses it. Otherwise it stays, because this plugin only removes roles currently set on a level. Remove it with a role editor if you need to.

= How do I add a role to the protected list? =

Add a filter to your theme's `functions.php`:

`add_filter('pmpro_protected_roles', function($roles) {
    $roles[] = 'shop_manager';
    return $roles;
});`

= What WordPress roles are protected by default? =

* `administrator`
* `editor`
* `author`
* `contributor`
* `customer` (WooCommerce)
* `subscriber`

= Is subscriber protected, given it's also the fallback role for non-members? =

Yes. Protection only blocks *removal* — a member who loses their last active membership is still reset to the site's default role (usually `subscriber`) exactly as before. Protecting it just means that once assigned, it can never be stripped again afterwards, the same as every other protected role.

= Does this work with WooCommerce? =

Yes — the `customer` role is in the protected list by default so WooCommerce customers are never affected by membership role changes.

== Screenshots ==

1. Choose the WordPress Role for a membership level, in the level's own settings.
2. The About tab: how roles are kept in sync, and every level's configured role at a glance.
3. The Sync tab: update all existing members in one click, with the protected roles that are never removed.
4. The Developers tab: the pmpro_protected_roles filter for adding your own protected roles.
5. The Upgrade tab: what you get with Pro, such as taster access, taking a deposit now and billing later, and previewing bulk updates.

== Changelog ==

= 2.2.2 =
* Security: Pro's Freemius SDK updated to 2.13.5, which includes security fixes

= 2.2.1 =
* Fix: Installing Pro while the free version is active no longer causes a fatal error; Pro now replaces the free version and keeps your settings
* Fix: Removed an upgrade notice that was showing next to Pro updates

= 2.2.0 =
* Change: The free version now shows what Pro adds, with a clearer Upgrade tab written around what you can do

= 2.1.12 =
* Change: Clearer wording on bulk re-sync, and a new FAQ on what happens to a level's old role

= 2.1.11 =
* Change: Clearer description of what the plugin is for and what you can do with roles

= 2.1.10 =
* First release on WordPress.org

== Upgrade Notice ==

= 2.1.10 =
First WordPress.org release.
