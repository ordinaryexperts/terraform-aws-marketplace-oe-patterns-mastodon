# Unreleased

# 3.0.0

**Upgrade notes for existing 2.x stacks. Plan a 1-hour maintenance window.**

* Upgrading to OE Mastodon Pattern 3.0.0 (Mastodon version 5.0.4, up from 4.6.14)
* Before you update, take a manual snapshot of the Aurora cluster (RDS console, the stack's `DbCluster`, Actions, Take snapshot). The update runs Mastodon's database migrations, and you can't roll the database back to 4.6 afterwards.
* Update the stack with the 3.0.0 template and keep your existing parameter values. Do not change `redis_cluster_cache_node_type` (`RedisClusterCacheNodeType`) in the same update; change it in a later update.
* ElastiCache moves in place from Redis OSS 7.0 to Valkey 8.2 (Redis data and the endpoint are kept; writes pause for a few seconds). The new instance has 60 minutes to finish booting (was 20) while it runs the database migrations; if they exceed that, the update rolls back.
* Users who haven't visited since Mastodon 4.3 are logged out once.
* The pattern AMI is Debian 13, so the SSH user for `asg_key_name` is `admin` (was `ubuntu`).
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv300`, which the module leaves at its default)
* See the pattern CHANGELOG for the full upgrade notes and rollback behaviour: https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-mastodon/blob/main/CHANGELOG.md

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
