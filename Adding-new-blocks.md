<table>
  <thead>
    <tr>
      <th></th>
      <th>Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Name</td>
      <td>string</td>
      <td>The block name</td>
    </tr>
    <tr>
      <td>options</td>
      <td>
        <table>
          <tbody>
            <tr>
              <th>Property</th>
              <th>Type</th>
              <th>Description</th>
            </tr>
            <tr>
              <td>autoGenerate</td>
              <td>array</td>
              <td>slab, stairs, wall and fence</td>
            </tr>
            <tr>
              <td>ignore</td>
              <td>array</td>
              <td>Can ignore any <a href="https://github.com/Seface-Studios/more-blocks-mod/blob/main/assets-generator/src/utils/Generators.js#L13-L19">Generators</a></td>
            </tr>
            <tr>
              <td>cracklableWith</td>
              <td>string</td>
              <td>The parent block id to be transformed into cracked version with Cracking Tool.</td>
            </tr>
            <tr>
              <td>smeltingWith</td>
              <td>string</td>
              <td>The parent block id to be melted into the new block.</td>
            </tr>
            <tr>
              <td>stoneCuttingWith</td>
              <td>string</td>
              <td>The parent block id to be used on Stonecutter to create the new block.</td>
            </tr>
            <tr>
              <td>craftingWith</td>
              <td>string</td>
              <td>The parent block id to be used on Crafting Table to craft the new block.</td>
            </tr>
          </tbody>
        </table>
      </td>
      <td>The main configuration for the new block.</td>
    </tr>
  </tbody>
</table>