# Changelog

## [0.6.0](https://github.com/sidick/amiga-rdb-rs/compare/v0.5.0...v0.6.0) (2026-12-04)


### ⚠ BREAKING CHANGES

* RdbBuilder's default RDB area is now 512 KiB of whole cylinders (capped at 1/16 of the disk, minimum one cylinder) instead of the first cylinder, so rdb_RDBBlocksHi and rdb_LoCylinder are higher on newly built images: Placement::Size partitions start later, and a Placement::Cylinders partition below the new rdb_LoCylinder is now refused with PartitionOverlapsRdbArea. Call reserved_blocks(geometry.cylinder_blocks() as u32) to get the old layout. Co-Authored-By: Claude <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_01AESscrtqwB8oEd1tCGRg6p

### Features

* reserve 512 KiB for the RDB area by default ([#16](https://github.com/sidick/amiga-rdb-rs/issues/16)) ([9a6f3f8](https://github.com/sidick/amiga-rdb-rs/commit/9a6f3f8ab62cb1f2927ca27a833dd23f7a6c78a0))

## [0.5.0](https://github.com/sidick/amiga-rdb-rs/compare/v0.4.1...v0.5.0) (2026-12-01)


### ⚠ BREAKING CHANGES

* add RdbEditor::remap_geometry, a heads/sectors remap that preserves every partition's byte range, with two new EditError variants ([#12](https://github.com/sidick/amiga-rdb-rs/issues/12))
* expose reserved, pre_alloc and interleave as fields on Partition ([#9](https://github.com/sidick/amiga-rdb-rs/issues/9))

### Features

* add Rdb::lseg_blocks and byte-exact Rdb::load_filesystem_exact ([#11](https://github.com/sidick/amiga-rdb-rs/issues/11)) ([b24e05a](https://github.com/sidick/amiga-rdb-rs/commit/b24e05a0feca40aa265e765aa71a85aa9f835e83))
* add RdbEditor::remap_geometry, a heads/sectors remap that preserves every partition's byte range, with two new EditError variants ([#12](https://github.com/sidick/amiga-rdb-rs/issues/12)) ([26dec5a](https://github.com/sidick/amiga-rdb-rs/commit/26dec5ad6ad78bb60db10208cf150b0515422c46))
* add RdbEditor::set_patch_flags to change a filesystem's patch flags without rewriting its driver ([#10](https://github.com/sidick/amiga-rdb-rs/issues/10)) ([e994fb4](https://github.com/sidick/amiga-rdb-rs/commit/e994fb401ebc6c0bf1b67122a71a2a094d7a0c55))
* expose reserved, pre_alloc and interleave as fields on Partition ([#9](https://github.com/sidick/amiga-rdb-rs/issues/9)) ([8133680](https://github.com/sidick/amiga-rdb-rs/commit/8133680b505c0bcd57ce42ee21db1b777810c984))
