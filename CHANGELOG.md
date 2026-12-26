# Unreleased

# 2.8.0

* Upgrading to OE Mastodon Pattern 2.8.0 (Mastodon version 4.6.14)
* The pattern AMI is now Debian 13 (trixie) instead of Ubuntu 24.04; the SSH user for `asg_key_name` is now `admin` (was `ubuntu`)
* The pattern now waits for the Redis endpoint at boot, and the Aurora PostgreSQL engine moves from 15.13 to 15.19 (in-place upgrade on stack update; plan a maintenance window)
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv280`, which the module leaves at its default)
* Tests: use the current test-account ACM certificate

# 2.7.0

* Upgrading to OE Mastodon Pattern 2.7.0 (Mastodon version 4.6.6)

# 2.6.0

* Upgrading to OE Mastodon Pattern 2.6.0 (Mastodon version 4.6.4)

# 2.5.0

* Upgrading to OE Mastodon Pattern 2.5.0 (Mastodon version 4.6.3)

# 2.4.0

* Upgrading to OE Mastodon Pattern 2.4.0 (Mastodon version 4.5.9)

# 2.3.0

* Upgrading to OE Mastodon Pattern 2.3.0 (Mastodon version 4.5.1)

# 2.2.0

* Upgrading to OE Mastodon Pattern 2.2.0 (Mastodon version 4.4.1)

# 2.1.0

* Upgrading to OE Mastodon Pattern 2.1.0 (Mastodon version 4.3.1)
* Adding test and GitHub actions

# 0.1.3

* Using bool type for variables

# 0.1.2

* Fixing IAM capabilities error

# 0.1.1

* Fixing validation error

# 0.1.0

* Initial module development
