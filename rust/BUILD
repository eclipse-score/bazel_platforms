# *******************************************************************************
# Copyright (c) 2026 Contributors to the Eclipse Foundation
#
# See the NOTICE file(s) distributed with this work for additional
# information regarding copyright ownership.
#
# This program and the accompanying materials are made available under the
# terms of the Apache License Version 2.0 which is available at
# https://www.apache.org/licenses/LICENSE-2.0
#
# SPDX-License-Identifier: Apache-2.0
# *******************************************************************************

package(default_visibility = ["//visibility:public"])

# The crate index uses QNX 7.1 triples as representatives for both SDP versions.
# Its host rustc cannot parse QNX 8 triples during cargo-bazel splicing.
config_setting(
    name = "aarch64-unknown-nto-qnx710",
    constraint_values = [
        "@platforms//cpu:aarch64",
        "@platforms//os:qnx",
    ],
)

config_setting(
    name = "x86_64-pc-nto-qnx710",
    constraint_values = [
        "@platforms//cpu:x86_64",
        "@platforms//os:qnx",
    ],
)

config_setting(
    name = "aarch64-unknown-nto-qnx800",
    constraint_values = [
        "@platforms//cpu:aarch64",
        "@platforms//os:qnx",
        "//version:sdp_8.0.0",
    ],
)

config_setting(
    name = "x86_64-pc-nto-qnx800",
    constraint_values = [
        "@platforms//cpu:x86_64",
        "@platforms//os:qnx",
        "//version:sdp_8.0.0",
    ],
)

config_setting(
    name = "x86_64-unknown-linux-gnu",
    constraint_values = [
        "@platforms//cpu:x86_64",
        "@platforms//os:linux",
    ],
)

config_setting(
    name = "x86_64-unknown-none",
    constraint_values = [
        "@platforms//cpu:x86_64",
        "@platforms//os:none",
    ],
)

config_setting(
    name = "aarch64-unknown-linux-gnu",
    constraint_values = [
        "@platforms//cpu:aarch64",
        "@platforms//os:linux",
    ],
)
