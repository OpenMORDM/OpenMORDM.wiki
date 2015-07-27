This page details several advanced features of the OpenMORDM web visualization toolkit.

### Welcome Page

When the web visualization toolkit is opened in a browser, the user typically first sees the 3D scatter plot.  However, a custom welcome page can be specified to provide additional information to the user.  This welcome page is set using the optional `welcome.panel` argument.

	welcome.panel <- function(input, output, session) {
		renderUI({
			list(h1("Custom Welcome Page"),
				 p("This is a custom welcome page."))
			})
	}

	explore(..., welcome.panel=welcome.panel)

### Selected Point Details

In the 3D plot, points can be selected by clicking with the left-mouse button.  Generally, selecting points highlights the point in the other plots.  However, a custom page can be displayed showing additional information about the selected point.

The example below create a bar plot for the selected point showing the decision variables.  It is a bit complex, but is demonstrating how to (1) determine the selected point, (2) generate a bar plot on the page, and (3) provide PNG, SVG, and EPS exports of the bar plot.  We recommend reading the [Shiny introductory tutorials](http://shiny.rstudio.com/) to gain a better understanding of how this code works.

	selection.panel <- function(data, input, output, session) {
		max.nfe <- attr(data[[length(data)]], "NFE")
		step.nfe <- max.nfe / length(data)
		
		to.index <- function(input) {
			if (is.null(input$nfe) || is.na(input$nfe)) {
				length(data)
			} else {
				input$nfe / step.nfe
			}
		}
		
		observe({
			do.custom <- function(input) {
				index <- to.index(input)
				set <- mordm.get.set(data, index)
				point <- set[input$selection,,drop=FALSE]
				
				names <- vector()
				year <- as.numeric(format(Sys.time(), "%Y"))
				
				for (i in 1:20) {
					names <- c(names, sprintf("%d - %d", year+5*(i-1), year+5*(i-1)+4))
				}
				
				oldmai <- par()$mai
				par(mai=c(oldmai[1]+1,oldmai[2],oldmai[3],oldmai[4]))
				barplot(point[1:20], xlab="", ylab="Industrial Pollution", 
						ylim=range(0, 0.1), cex.lab=1.3, las=2, names.arg=names,
						main="Pollution Control Strategy for the Selected Solution")
				par(mai=oldmai)
			}
			
			output$custom.view <- renderPlot({
				if (exists("default.par", mordm.globals)) par(get("default.par", mordm.globals))
				
				if (input$colormap.black) {
					par(bg="black", fg="white", col="white", col.axis="white", col.lab="white", col.main="white", col.sub="white")
				} else {
					par(bg="white", fg="black", col="black", col.axis="black", col.lab="black", col.main="black", col.sub="black")
				}
				
				assign("default.par", par(no.readonly=TRUE), mordm.globals)
				do.custom(input)
			})
			
			to.image.size <- function(session, id, dpi=72) {
				if (session$input$custom_image) {
					list(width=session$input$image.width, height=session$input$image.height)
				} else {
					list(width=session$clientData[[paste("output_", id, "_width", sep="")]]/dpi,
						 height=session$clientData[[paste("output_", id, "_height", sep="")]]/dpi)
				}
			}
			
			output$download.custom.png <- downloadHandler(
				filename = "custom.png",
				content = function(file) {
					size <- to.image.size(session, "custom.view")
					png(file, height=size$height, width=size$width, units="in", res=72)
					do.custom(input)
					dev.off()
				})
			
			output$download.custom.svg <- downloadHandler(
				filename = "custom.svg",
				content = function(file) {
					size <- to.image.size(session, "custom.view")
					svg(file, height=size$height, width=size$width)
					do.custom(input)
					dev.off()
				})
			
			output$download.custom.eps <- downloadHandler(
				filename = "custom.eps",
				content = function(file) {
					size <- to.image.size(session, "custom.view")
					postscript(file, height=size$height, width=size$width)
					do.custom(input)
					dev.off()
				})
		})
		
		renderUI({
			index <- to.index(input)
			set <- mordm.get.set(data, index)
			
			if (is.null(input$selection) || is.na(input$selection) || input$selection <= 0 || input$selection > nrow(set)) {
				p("Select a point on the 3D Plot page to view details.")
			} else {
				sidebarLayout(
					sidebarPanel(
						p("You can provide a custom Shiny interface that will display details for the currently selected point.  In this example, the figure to the right shows the pollution control strategy for the lake problem."),
						br(),
						br(),
						h4("Download"),
						downloadButton("download.custom.png", "PNG Image"),
						downloadButton("download.custom.svg", "SVG Image"),
						downloadButton("download.custom.eps", "EPS File")),
					mainPanel(plotOutput("custom.view")))
			}
		})
	}

	explore(..., selection.panel=selection.panel)

**Next: [Known Issues / Troubleshooting](Known Issues)**