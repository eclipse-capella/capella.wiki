## Extensions Points
Add some dependencies to your plugins, as [Create Basic Addon](https://github.com/eclipse/capella/wiki/Create-Addons#how-to-create-an-basic-addon-adding-a-menu)

**org.eclipse.ui.commands**

```java
<extension point="org.eclipse.ui.commands">
   <category
         id="org.polarsys.capella.xxxx.category1"
         name="Extension commands">
   </category>
   <command
         categoryId="org.polarsys.capella.xxxx.category1"
         description="Command 1"
         id="org.polarsys.capella.xxxx.command1"
         name="Command 1">
   </command>
</extension>
```

**org.eclipse.ui.handlers**

```java
<extension point="org.eclipse.ui.handlers"> 
  <handler commandId="org.polarsys.capella.xxxx.command1"
         class="org.polarsys.capella.xxxx.handlers.Command1Handler">
  </handler>
</extension>
```

**org.eclipse.ui.menus**

```java
<extension point="org.eclipse.ui.menu">
   <menuContribution locationURI="popup:org.eclipse.ui.popup.any?after=additions">
      
      <menu id="org.polarsys.capella.xxxx"
           label="XXXXXX">

           <separator visible="true" name="mainCommands"/>

      </menu>
   </menuContribution>

   <menuContribution locationURI="popup:org.polarsys.capella.xxxx?after=mainCommands">
      <command
            commandId="org.polarsys.capella.xxxx.command1"
            id="org.polarsys.capella.xxxx.command1"
            style="push">
            
            <visibleWhen
    		checkEnabled="false">
		   <with variable="activeMenuSelection">
		      <iterate
		           ifEmpty="false">
		         <or>
                        <!-- Enable on Diagram elements -->
                        <!--instanceof
                              value="org.eclipse.gmf.runtime.diagram.ui.editparts.IGraphicalEditPart">
                        </instanceof-->

                        <!-- Enable on Model elements -->
                        <instanceof
                              value="org.eclipse.emf.ecore.EObject">
                        </instanceof>

                        <!-- Enable on Aird file -->
                        <!--adapt type="org.eclipse.core.resources.IResource">
			      <test property="org.eclipse.core.resources.extension" value="aird" />
			</adapt-->
                     </or>
		      </iterate>
		   </with>
		</visibleWhen>

      </command>
   </menuContribution>

</extension>
```

**org.eclipse.ui.commandImages**

```java
<extension point="org.eclipse.ui.commandImages">
    
     <image commandId="org.polarsys.capella.xxxx.command1"
            icon="icons/full/etool16/add_element.gif">
     </image>

</extension>
```

## Command Handler

Create a class for your command in the src folder (with java packages) similar to:

You can inherit this following class and create an AbstractReadWriteCommand where you perform model modifications.

```java
import java.util.Collection;

import org.eclipse.core.commands.AbstractHandler;
import org.eclipse.core.commands.ExecutionEvent;
import org.eclipse.core.commands.ExecutionException;
import org.eclipse.emf.ecore.EObject;
import org.eclipse.jface.viewers.ISelection;
import org.eclipse.jface.viewers.IStructuredSelection;
import org.eclipse.ui.handlers.HandlerUtil;
import org.polarsys.capella.common.ef.command.ICommand;
import org.polarsys.capella.common.helpers.TransactionHelper;
import org.polarsys.capella.core.model.handler.helpers.CapellaAdapterHelper;

public abstract class CommandHandler extends AbstractHandler {

  protected abstract ICommand createCommand(Collection<EObject> selection);

  public Object execute(final ExecutionEvent event) throws ExecutionException {
    return execute(HandlerUtil.getCurrentSelection(event));
  }

  public Object execute(ISelection selection) {
    Collection<EObject> semanticElements = CapellaAdapterHelper
        .resolveSemanticObjects(((IStructuredSelection) selection).toList());
    ICommand cmd = createCommand(semanticElements);
    TransactionHelper.getExecutionManager(semanticElements).execute(cmd);
    return null;
  }

}
```

```java
import java.util.Collection;

import org.eclipse.emf.ecore.EObject;
import org.polarsys.capella.common.ef.command.AbstractReadWriteCommand;
import org.polarsys.capella.common.ef.command.ICommand;
import org.polarsys.capella.core.data.ctx.SystemFunction;

public class Command1Handler extends CommandHandler {

  @Override
  protected ICommand createCommand(Collection<EObject> selection) {

    return new AbstractReadWriteCommand() {

      @Override
      public void run() {
        System.out.println(selection.toString());

        for (EObject object : selection) {
          if (object instanceof SystemFunction) {
            ((SystemFunction) object).setName("new name");
          }
        }
      }

    };
  }
}
```

And reference it into the `handler` section of the plugin.xml file (there shall have no warning)


## Example

A more complex example importing elements from another DSL/metamodel to a Capella model with iterativity (based on diff/merge technology) :

[APA to Capella Example](http://git.eclipse.org/c/diffmerge/org.eclipse.emf.diffmerge.coevolution.git/tree/core/examples/apa)
