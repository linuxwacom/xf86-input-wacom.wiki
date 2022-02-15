## Commit message format ##
The commit message format follows the following style:
~~~
One line summary less than 72 characters
   (a single blank line)
A multi-line or multi-paragraph message describing the change in more 
detail and, most of all, describes your motivation for this patch.

If you want to, you can include compiler output or statistics here too.
    (a single blank line)
(sign-off section)
~~~

The goal of a commit message is to communicate the motivation and mechanics of a change. It provides the context required for others to review the patch for correctness, and breadcrumbs to your future self if it later has to be debugged. As always when coding, common-sense is key to writing a good message. Some changes are so obvious or trivial that they can be described in a single sentence; others are so subtle or extensive that it may take a few paragraphs to explain.


## Signing off your patch ##
The end of every commit message should have a "sign-off section" which contains additional metadata in a standardized form. At minimum this section should have a `Signed-off-by` tag, but it is encouraged to add other tags which may be relevant. For example, if your patch fixes a bug, include the hash and patch title of the patch you are fixing in your commit message along with a link to any relevant bug reports. If this is Linux kernel patch that fixes a bug, you may also want to CC stable with the earliest version of the kernel that contains this bug.

The following is an example of a sign-off section with a few different tags:
~~~
Signed-off-by: Ada Lovelace <ada@example.com>
Fixes: c7f0522a1ad1 ("HID: wacom: add Intuos 42 support")
Link: https://github.com/linuxwacom/input-wacom/issues/4243
Cc: <stable@vger.kernel.org> # v4.5+
~~~

Here is a list of common tags and their meanings:
| Tag | Meaning |
|-----|---------|
| `Signed-off-by: Adam Apple <adam@domain.tld>` | Certifies that the named person wrote this patch or otherwise has the right to pass it on as a open-source patch. |
| `Acked-by: Bella Blue <bella@domain.tld>` | Certifies that the named person approves of the patch but has not spent significant time reviewing/testing it. |
| `Reviewed-by: Cooper Clay <cooper@domain.tld>` | Certifies that the named person has read through the patch in detail and believes it to be correct. |
| `Tested-by: Dianne Dunn <dianne@domain.tld>` | Certifies that the named person has tested the patch and did not encounter any bugs. |
| `CC: Edgar Elm <edgar@domain.tld>` | Indicates another person who should be (automatically) notified when the patch is sent. |
| `CC: <stable@vger.kernel.org> #vX.Y+` | Indicates that the patch should be automatically backported to the "X.Y" and newer "stable" kernels. |
| `Fixes: abcdef012345 ("Full commit title")` | Provides a reference to the ID and title of the commit which introduced the bug that this commit fixes. |
| `Link: https://some.url/issue/12345` | Provides a link to the bug report that was filed for the issue fixed by this commit. |

For more information on signing-off your patch, and making patches in general, see the [kernel guidelines](https://www.kernel.org/doc/html/v4.12/process/submitting-patches.html).
