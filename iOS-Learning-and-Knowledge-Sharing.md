# SOLID Principles
 It represents five principles of object-oriented programming: 
Single responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion.

By these principles we can solve the main problems of a bad architecture:
• Fragility: A change may break unexpected parts—it is very difficult to detect if you don’t have good test coverage.
• Immobility: A component is difficult to reuse in another project—or multiple places of the same project—because it has too many coupled dependencies.
• Rigidity: A change requires a lot of effort because affects several parts of the project.

## The Single Responsibility Principle (SRP)
### Means: Every class we create or change should have only one responsibility

### Example (By Ajaikumar) : 

     class  CustomDataController{

	func  getAllConversations(){

            let  jsonData =  requestDataFromAPl()
	    let  conversations =  parseAndCreateConversationsFrom(data:jsonData)
	    saveToDatabase(conversations:  conversations)
         }

         private  func  requestDataFromAPI(){
		//  sends  API  Request  to  get  conversations  json  data
         }

         private  func  parseAndCreateConversationsFrom(data:Any){
		//  Parse  the  data  and  create  an array  of  Conversation  objects
         }

         private  func  saveToDatabase(conversations:[Any]){
		//  save  conversations  to  CoreDataController
         }
      
In the above example, a class is having different responsibilities and it is breaking the Single Responsibility Principle. We can achieve this by the following code.

      class  CustomDataController{
	
        let  netCore = NetAPICore()
	let  conversationFactory = ConversationFactory()
	let  coreDataController = CoreDataController()

      func  getAllConversations(){
	let  jsonData = netCore.requestDataFromAPl()
	let  conversations = 	conversationFactory.parseAndCreateConversationsFrom(data:jsonData)
	coreDataController.saveToDatabase(conversations:  conversations)
	}
     }

    class  NetAPICore{
        func  requestDataFromAPI(){
		//  sends  API  Request  to get  conversations  json  
	}
     }

   class  ConversationFactory{
	func parseAndCreateConversationsFrom(data:Any)   {
		//  Parse  the  data  and  create an array of Conversation  objects
	}
    }

   class  CoreDataController                                          {
	func  saveToDatabase(conversations: [Any]){
			//  save  conversations  to CoreDataController
	}
   }

This principle helps you to keep your classes as clean as possible, and we have the advantage of testing each and every API separately.

## Open Closed Principle
### Means: “Classes and Modules should be open for extension but closed for modification”

To understand this principle easily let's take a basic example of calculating the area of a geometry shape.

    Class Rectangle{

          let rWidth = 0
          let rHeight = 0

       init(widthParam: Double, heightParam: Double){
            rWidth =  widthParam  
		rHeight = heightParam
	}
    }

   Class AreaOfRechtangle{
           func calcArea(rect: Rectangle) -> Double{
		return rect.rWidth * rect.rHeight
	   }
   }

Now the requirement has a new feature, that is to calculate the area of not only Rectangle even for Circle, Then we need to change our code again. So, We can overcome this by implementing Protocols.

   protocol Shape{
      func area() -> Double
   }

   class Rectangle: Shape{
        let rWidth = 0
        let rHeight = 0

    internal func calcArea(rect: Rectangle) -> Double{
		return “Return Rectangle area calculation here”
	}
     }

    class Circle: Shape{
        let rWidth = 0
        let rHeight = 0

    internal func calcArea(rect: Rectangle) -> Double{
		return “Return Circle area calculation here”
	}
    }

    class AreaCalc{
	  func area(shape: Shape) -> Double{
		return shape.area()
	  }
     } 
 
If there is a requirement tomorrow to calculate the area of even Triangle, we should be able to achieve it without modifying the existing AreaCalculator class.

//Continue in the next class by Ajaikumar