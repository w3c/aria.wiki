## Current DIV Mapping

<table><tbody><tr><th><a href="https://www.w3.org/TR/wai-aria-1.1/"><abbr title="Accessible Rich Internet Application">WAI-ARIA<!---0.198688%--></abbr></a></th><td>No corresponding role</td></tr><tr><th><a href="https://msdn.microsoft.com/en-us/library/dd373608%28v=VS.85%29.aspx"><abbr title="Microsoft Active Accessibility">MSAA<!---0.198688%--></abbr></a> + <a href="http://accessibility.linuxfoundation.org/a11yspecs/ia2/docs/html/">IAccessible2</a></th><td>
                  <div class="general">
                    May not have an accessible object if has no semantic meaning. Otherwise,
                  </div>
                  <div class="role">
                    <span class="type">Roles: </span><code>ROLE_SYSTEM_GROUPING</code>; <code>IA2_ROLE_SECTION</code>
                  </div>
                  <div class="ifaces">
                    <span class="type">Interfaces: </span>
                    <code>IAccessibleText2</code>; <code>IAccessibleHypertext2</code>;
                  </div>
                </td></tr><tr><th><a href="https://msdn.microsoft.com/en-us/library/ms726297%28v=VS.85%29.aspx"><abbr title="User Interface Automation">UIA<!---0.198688%--></abbr></a></th><td>
                  <div class="ctrltype"><span class="type">Control Type: </span><code>Group</code></div>
                </td></tr><tr><th><a href="https://developer.gnome.org/atk/stable/">ATK</a></th><td>
                  <div class="general">
                    May not have an accessible object if has no semantic meaning. Otherwise
                  </div>
                  <div class="role">
                    <span class="type">Role: </span>
                    <code>ATK_ROLE_SECTION</code>
                  </div>
                   <div class="ifaces">
                    <span class="type">Interfaces: </span><code>AtkText</code>; <code>AtkHypertext</code>
                  </div>
                </td></tr><tr><th><a href="https://developer.apple.com/reference/appkit/nsaccessibility">AX</a></th><td>
                    <div class="role">
                        <span class="type">AXRole: </span><code>AXGroup</code>
                    </div>
                    <div class="subrole">
                        <span class="type">AXSubrole: </span><code>(nil)</code>
                    </div>
                    <div class="roledesc">
                        <span class="type">AXRoleDescription: </span><code>"group"</code>
                    </div>
                </td></tr><tr><th>Comments</th><td></td></tr></tbody>
</table>

## Current SPAN Mapping

<table><caption><a href="https://www.w3.org/TR/html/textlevel-semantics.html#the-span-element"><code>span</code></a></caption><tbody><tr><th><a href="https://www.w3.org/TR/wai-aria-1.1/"><abbr title="Accessible Rich Internet Application">WAI-ARIA<!---0.198688%--></abbr></a></th><td>No corresponding role</td></tr><tr><th><a href="https://msdn.microsoft.com/en-us/library/dd373608%28v=VS.85%29.aspx"><abbr title="Microsoft Active Accessibility">MSAA<!---0.198688%--></abbr></a> + <a href="http://accessibility.linuxfoundation.org/a11yspecs/ia2/docs/html/">IAccessible2</a></th><td><div class="general">Not mapped</div></td></tr><tr><th><a href="https://msdn.microsoft.com/en-us/library/ms726297%28v=VS.85%29.aspx"><abbr title="User Interface Automation">UIA<!---0.198688%--></abbr></a></th><td>
                    <div class="ctrltype">
                        <span class="type">Control Type: </span><code>Group</code>
                    </div>
                </td></tr><tr><th><a href="https://developer.gnome.org/atk/stable/">ATK</a></th><td><div class="general">Not mapped</div></td></tr><tr><th><a href="https://developer.apple.com/reference/appkit/nsaccessibility">AX</a></th><td>
                    <div class="role">
                        <span class="type">AXRole: </span><code>AXGroup</code>
                    </div>
                    <div class="subrole">
                        <span class="type">AXSubrole: </span><code>(nil)</code>
                    </div>
                    <div class="roledesc">
                        <span class="type">AXRoleDescription: </span><code>"group"</code>
                    </div>
                </td></tr><tr><th>Comments</th><td></td></tr></tbody></table>