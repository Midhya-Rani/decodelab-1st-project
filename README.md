package newjavap;
import java.util.Scanner;

public class DecolabProject {
	
	
	    static String getResponse(String input) {
	        String msg = input.toLowerCase().trim();
	        if (msg.equals("hello") || msg.equals("hi") || msg.equals("hey")
	                || msg.equals("howdy") || msg.equals("greetings")) {
	            return "Hello!  I'm RuBot. How can I help you today?";
	        }
	        else if (msg.contains("how are you") || msg.contains("how r u")
	                || msg.contains("how do you do")) {
	            return "I'm just a bunch of if-else statements, but I'm doing great!  How about you?";
	        }
	        else if (msg.contains("your name") || msg.contains("who are you")
	                || msg.contains("what are you")) {
	            return "I'm RuBot  — a simple rule-based chatbot built in Java!";
	        }
	        else if (msg.contains("your age") || msg.contains("how old")) {
	            return "I was born the moment this Java class was compiled. So... seconds old? ⏱️";
	        }
	        else if (msg.equals("help") || msg.contains("what can you do")
	                || msg.contains("commands")) {
	            return """
	                    📋 Here's what you can ask me:
	                      • Greetings  : hello, hi, hey
	                      • About me   : who are you, your name, your age
	                      • Status     : how are you
	                      • Weather    : weather
	                      • Jokes      : tell me a joke
	                      • Math       : calculate <expr>  e.g.  calculate 5 + 3
	                      • Advice     : give me advice
	                      • Time       : what time is it
	                      • Exit       : bye, exit, quit
	                    """;
	        }
	        else if (msg.contains("weather")) {
	            return "I can't check live weather yet, but it's always a good day to code! ";
	        }
	        else if (msg.contains("joke") || msg.contains("funny")) {
	            String[] jokes = {
	                "Why do Java developers wear glasses? Because they don't C#! ",
	                "I told my computer I needed a break. Now it won't stop sending me Kit-Kat ads. ",
	                "A SQL query walks into a bar, walks up to two tables and asks... 'Can I join you?' ",
	                "Why did the programmer quit his job? Because he didn't get arrays! "
	            };
	            int index = (int) (Math.random() * jokes.length);
	            return jokes[index];
	        }
	        else if (msg.startsWith("calculate ")) {
	            return calculate(msg.replace("calculate ", "").trim());
	        }
	        else if (msg.contains("advice") || msg.contains("suggest")) {
	            String[] advice = {
	                " Keep learning — every expert was once a beginner.",
	                "Write clean code today; your future self will thank you.",
	                " Break big problems into small pieces.",
	                "Read documentation. It's not as boring as it sounds. 📖",
	                " Practice daily. Consistency beats intensity."
	            };
	            int index = (int) (Math.random() * advice.length);
	            return advice[index];
	        }
	        else if (msg.contains("time") || msg.contains("date")) {
	            return "Current time: " + new java.util.Date();
	        }
	        else if (msg.equals("bye") || msg.equals("exit") || msg.equals("quit")
	                || msg.equals("goodbye") || msg.equals("see you")) {
	            return "EXIT";  
	        }
	        else if (msg.contains("thank")) {
	            return "You're welcome!  Anything else I can help with?";
	        }
	        else {
	            return " Hmm, I didn't understand that.\n"
	                 + "   Type 'help' to see what I can do!";
	        }
	    }
	    static String calculate(String expr) {
	        try {
	            
	            if (expr.contains("+")) {
	                String[] p = expr.split("\\+");
	                double result = Double.parseDouble(p[0].trim()) + Double.parseDouble(p[1].trim());
	                return "Result: " + formatResult(result);
	            } else if (expr.contains("-")) {
	                String[] p = expr.split("-");
	                double result = Double.parseDouble(p[0].trim()) - Double.parseDouble(p[1].trim());
	                return "Result: " + formatResult(result);
	            } else if (expr.contains("*")) {
	                String[] p = expr.split("\\*");
	                double result = Double.parseDouble(p[0].trim()) * Double.parseDouble(p[1].trim());
	                return " Result: " + formatResult(result);
	            } else if (expr.contains("/")) {
	                String[] p = expr.split("/");
	                double divisor = Double.parseDouble(p[1].trim());
	                if (divisor == 0) return " Division by zero is not allowed!";
	                double result = Double.parseDouble(p[0].trim()) / divisor;
	                return " Result: " + formatResult(result);
	            } else {
	                return "Please use format: calculate <num> <+|-|*|/> <num>";
	            }
	        } catch (Exception e) {
	            return " Invalid expression. Example: calculate 10 + 5";
	        }
	    }

	    static String formatResult(double d) {
	        return (d == (long) d) ? String.valueOf((long) d) : String.valueOf(d);
	    }
	    public static void main(String[] args) {
	        Scanner scanner = new Scanner(System.in);

	        System.out.println("╔════════════════════════════════════════╗");
	        System.out.println("║           RuBot — Rule-Based Chatbot   ║");
	        System.out.println("║  Type 'help' for commands | 'bye' exit ║");
	        System.out.println("╚════════════════════════════════════════╝");
	        System.out.println();

	      
	        while (true) {
	            System.out.print("You  : ");
	            String userInput = scanner.nextLine();

	            if (userInput == null || userInput.isBlank()) {
	                System.out.println("RuBot: Please type something! \n");
	                continue;
	            }

	            String response = getResponse(userInput);

	            
	            if (response.equals("EXIT")) {
	                System.out.println("RuBot: Goodbye!  See you next time!\n");
	                break;
	            }

	            System.out.println("RuBot: " + response);
	            System.out.println();
	        }

	        scanner.close();
	    }
	}


