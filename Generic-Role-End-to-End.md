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

## Proposed Generic Role

	<div class="role" id="generic">
			<rdef>generic</rdef>
			<div class="role-description">
				<p>A nameless container <a>element</a> that has no semantic meaning on its own, but can provide accessible states and properties for its descendants.</p>
				<p>Contrast with <rref>group</rref>, which semantically groups its descendants in a named container.</p>
				<p>The <pref>aria-textseparation</pref> <a>attribute</a> of a <rref>generic</rref> indicates how its text content is separated from adjacent text content of adjacent <code>generic</code> elements.</p>
			</div>
			<table class="role-features">
				<caption>Characteristics:</caption>
				<thead>
					<tr>
						<th scope="col">Characteristic</th>
						<th scope="col">Value</th>
					</tr>
				</thead>
				<tbody>
					<tr>
						<th class="role-abstract-head" scope="row">Is Abstract:</th>
						<td class="role-abstract"> </td>
					</tr>
					<tr>
						<th class="role-parent-head" scope="row">Superclass Role:</th>
						<td class="role-parent"><rref>structure</rref></td>
					</tr>
					<tr>
						<th class="role-children-head" scope="row">Subclass Roles:</th>
						<td class="role-children">Placeholder</td>
					</tr>
					<tr>
						<th class="role-base-head" scope="row">Base Concept:</th>
						<td class="role-base"> </td>
					</tr>
					<tr>
						<th class="role-related-head" scope="row">Related Concepts:</th>
						<td class="role-related"><a href="https://www.w3.org/TR/html/grouping-content.html#the-div-element"><abbr title="Hypertext Markup Language">HTML</abbr> <code>div</code></a>, <a href="https://www.w3.org/TR/html/textlevel-semantics.html#the-span-element"><abbr title="Hypertext Markup Language">HTML</abbr> <code>span</code></a></td>
					</tr>
					<tr>
						<th class="role-scope-head" scope="row">Required Context Role:</th>
						<td class="role-scope"> </td>
					</tr>
					<tr>
						<th class="role-mustcontain-head" scope="row">Required Owned Elements:</th>
						<td class="role-mustcontain"> </td>
					</tr>
					<tr>
						<th class="role-required-properties-head">Required States and Properties:</th>
						<td class="role-required-properties"> </td>
					</tr>
					<tr>
						<th class="role-properties-head" scope="row">Supported States and Properties:</th>
						<td class="role-properties">
							<ul>
								<li><pref>aria-textseparation</pref></li>
							</ul>
						</td>
					</tr>
					<tr>
						<th class="role-inherited-head" scope="row">Inherited States and Properties:</th>
						<td class="role-inherited">Placeholder</td>
				</tr>
					<tr>
						<th class="role-namefrom-head" scope="row">Name From:</th>
						<td class="role-namefrom">contents</td>
					</tr>
					<tr>
						<th class="role-namerequired-head" scope="row">Accessible Name Required:</th>
						<td class="role-namerequired"> </td>
					</tr>
					<tr>
						<th class="role-namerequired-inherited-head" scope="row">Inherits Name Required:</th>
						<td class="role-namerequired-inherited"> </td>
					</tr>
					<tr>
						<th class="role-childpresentational-head" scope="row">Children Presentational:</th>
						<td class="role-childpresentational"> </td>
					</tr>
					<tr>
						<th class="role-presentational-inherited-head" scope="row">Inherits Presentational:</th>
						<td class="role-presentational-inherited"> </td>
					</tr>
				</tbody>
			</table>
		</div>
