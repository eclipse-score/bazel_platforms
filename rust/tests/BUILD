# Copyright (c) 2026 Contributors to the Eclipse Foundation
# SPDX-License-Identifier: Apache-2.0

genrule(
    name = "selected_triple",
    outs = ["selected_triple.txt"],
    cmd = select({
        "//rust:aarch64-unknown-linux-gnu": "echo aarch64-unknown-linux-gnu > $@",
        "//rust:aarch64-unknown-nto-qnx710": "echo aarch64-unknown-nto-qnx710 > $@",
        "//rust:aarch64-unknown-nto-qnx800": "echo aarch64-unknown-nto-qnx800 > $@",
        "//rust:x86_64-pc-nto-qnx710": "echo x86_64-pc-nto-qnx710 > $@",
        "//rust:x86_64-pc-nto-qnx800": "echo x86_64-pc-nto-qnx800 > $@",
        "//rust:x86_64-unknown-linux-gnu": "echo x86_64-unknown-linux-gnu > $@",
        "//rust:x86_64-unknown-none": "echo x86_64-unknown-none > $@",
    }),
    tags = ["manual"],
)
